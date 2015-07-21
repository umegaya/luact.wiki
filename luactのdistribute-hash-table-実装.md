luactのdistribute hash table 実装
=================================

## このドキュメントは
luactのdistribute hash table(以下DHT)の実装について概要を記述します。
luactのDHT(以下LDHT)は基本的にcockroachdbのkv serverの実装を下敷きにしています。そういう意味ではcockroachdbのkvの実装の解説としても読めると思います。




## 目次
```
- 概要
- cockroachDBとの違い
- MVCC
 - HLC
 - データ構造
 - keyのエンコーディングと並び順
- データベース操作
 - timestamp
 - transactionがある場合
  - resolve txn conflict
  - new timestamp on restart
 - transactionがない場合
 - 範囲があるコマンドの場合
- 耐障害性
 - raft
 - gossip
- range
 - 構造
 - ライフサイクル
 - rangeへの操作
  - split
  - merge
  - rebalance
```




## 概要
LDHTは複数台のコンピューティングノード(以下ノード)を用いて、byte列をkey/valueとした１つの巨大なsorted mapのセマンティクスを提供するdistributed key-value storeです。以下のような特性があります。

1. transationality
MVCCを基にしたSI, SSIの実装により、get/put/deleteなどに加えて、範囲指定読み出し(scan)、削除(delete_range)、マージ(merge)※といった操作をLDHTに対してトランザクショナルに行うことができます。つまり、LDHTに対する１連のトランザクション操作は中途半端な状態で完了することがない、ということが保証されるということです。加えて、２つの分離レベルの内、SSI(serialized snapshot isolation)においては主要なanomalyが発生しないことが保証されます。SI(snapshot isolation)はより高速ですが、write skewのような一部のanomalyを起こす可能性があります。
※rocksDBで提案された概念で、casやincrementといった操作を抽象化したもの。

2. scalablity
LDHTはrangeという、DHTに含まれるkeyのある範囲(start key/end key)を抽象化したデータ構造を基本として構成されています。１つのrangeが保持するkey-valueの量は数十MB程度ですが、２レベルの階層構造(rangeの集合を保持するrange、rangeの集合を保持するrangeの集合を保持するrange)を持つことで、全体として非常に大きな容量のデータを保持することができるようになっています。1rangeを64MB、1つのrangeのサイズとkey長が合わせて平均256B程度とすると、64MB * (64MB / 256B) ^ 2 == 64MB * (2 ^ 18) ^ 2 == 2 ^ (26 + 36) == 2 ^ 62 == 4EB 程度の論理データを保持できます。LDHTへの読み書きはrange単位で、それを管理するノードに分散されることによってスケールします。各マシンは自身が保持しているkey valueの容量を監視しており、必要に応じて自らを分割ないし、他のrangeと結合することによってrangeが保持するデータ量をmin ~ max (configurable)bytesに維持します。これにより、データ量が増えたとしてもノードを追加することによって、r/wの処理能力を線形に増加させることができます。

3. availablity
このavailabilityはCAPにおけるAではなく、いわゆるhighly-availableにあたります。LDHTはCAPにおいてはC+Pとなることに注意してください。(CAP的なavailableとhighly-availableの違いについては[ここ](http://blog.thislongrun.com/2015/04/cap-availability-high-availability-and_16.html)なとを参照のこと）このリンク先にもあるように、C+PなDBはHAにはなりうるため、CAP theoremには矛盾しません。逆にnetwork partitionが起きた場合には、一部のノードはリクエストに正常に応答できなくなります(no CAP available)。
rangeはrocksDBをバックエンドとしてデータを記録し、自身のrangeが管理するデータの操作のためにraft consensus groupを作成します。これにより、すべてのkey valueは最低３つ(configurable)のrangeに複製されて永続化されます。これにより少なくとも複製の数に応じた数の障害に対してhighly-availableとなります。さらに可用性を高める為、rangeのconsensus groupを構成するノードの数が恒久的な障害によって減った場合は、そのrangeのconsensus groupのleaderが新しくrangeを割り当てるノードを探し、そこに新しく減ったrangeを割り当てることも行います。


kvへのアクセスの概要((1)~(6)はアクセスがトランザクションの一部の場合、状態によって適切にリトライされる)
```
┌──────────────────────────────────┐                                ┌────────────────┐
│server1                           │                                │     client     │
│ ┌──────────────────────────────┐ │(3)write put raftlog via actor  │(usually another│
│ │range(replica1-1)    ┌───────┐│ │              msg               │ server node in │
│ │(5)apply log to MVCC │       ◀┼─┼────────────────────────────────┤    cluster)    │
│ │(its replayed also in│       ││ │  (6)return result of applying  │ eg) put(k, v)  │
│ │   other replicas)   │raftlog├┼─┼────────────────────────────────▶                │
│ │┌──────────────────┐ │       ││ │(4)replicate put log to replicas│   (1)range     │
│ ││       MVCC       │ │       ├┼─┼─────┐                          │ lookup by key  │
│ │└──────────────────┘ └───────┘│ │     │                          │┌──────────────┐│
│ └──────────────────────────────┘ │     │                          ││ range caches ││
│           ranges...              │     │                          ││┌────────────┐││
└──────────────────────────────────┘     │                          │││ start key1 │││
┌──────────────────────────────────┐     │                          │││  end key1  │││
│server2                           │     │                          │││┌──────────┐│││
│┌───────────────────────────────┐ │     │                          ││││replica1-1││││
││range(replia1-2)               │ │     │                          ││││replicas..││││
││┌──────────────────┐┌─────────┐│ │     │   (2)if range not found  │││└──────────┘│││
│││       MVCC       ││ raftlog ◀┼─┼─────┤   in cache, *scan* (so   ││└────────────┘││
││└──────────────────┘└─────────┘│ │     │  its usual operation of  ││┌────────────┐││
│└───────────────────────────────┘ │     │     dht) it from its     │││ start key2 │││
│           ranges...              │     │       meta-range by      │││  end key2  │││
└──────────────────────────────────┘     │  specifying metakey and  │││┌──────────┐│││
┌──────────────────────────────────┐     │     meta kind of it.     ││││replica2-1││││
│server3                           │     │   ┌──────────────────────┼┤││replicas..││││
│┌───────────────────────────────┐ │     │   │                      │││└──────────┘│││
││range(replia1-3)               │ │     │   │                      ││└────────────┘││
││┌──────────────────┐┌─────────┐│ │     │   │                      ││  caches...   ││
│││       MVCC       ││ raftlog ◀┼─┼─────┘   │                      │└──────────────┘│
││└──────────────────┘└─────────┘│ │         │                      └────────────────┘
│└───────────────────────────────┘ │         │
│           ranges...              │         │
└──────────────────────────────────┘         │
            servers..◀───────────────────────┘
```




## cockroachDBとの違い
- rocksDBのcolumn_familyを使って別種のデータのpartitionを定義しています。例えば、meta1, meta2などのデータのロケーション管理データやトランザクションデータなどは、それぞれ別のcolumn_familyに保存されます。一方、cockroachDBでは、すべてのデータは１つのcolumn_familyに書き込まれます。また、データがMVCC(後述)に属するものかそうでないかもデータに書き込まれています。LDHTではcolumn_family自体が違う為、単純にcolumn_familyにフラグを１つ立てているだけです。cockroachDBでこのようになっている理由は、rocksDBに過度に依存するのを避けたのかもしれないと考えています。
- 後述するように、MVCCに記録されるkeyの並び順がcockroachと逆です。




## MVCC
MVCC(multi version concurrency control)はロックフリーで複数のプロセスがデータベースを読み書きできるような実装の手法の１つです。
luactでは、１つのキーに対して、時刻が異なる複数の書き込みによる値を保持し、読み出しの時刻に対応した値を返すことでロックすることなく任意の時刻における読み出し、書き込みを許容することによってMVCCを実装しています。

### hivrid logical clock (HLC)
luactのMVCCはrocksDBによって提供された通常のkey-value方式のDBMSの上に構築されており、[hivrid logical clock(HLC)](http://www.cse.buffalo.edu/tech-reports/2014-04.pdf)によりバージョン付けされます。HLCは各ノードでハードウェア的に記録された時刻と、イベントが発生するごとにインクリメントされる論理時刻を組み合わせた一種のタイムスタンプであり、他のノードから受信したタイムスタンプによってvector clock的に更新されます。これにより、次の操作に利用されるタイムスタンプは必ず今までこのノードで読み書きされたタイムスタンプより大きくなることが保証されます。
このドキュメントにおいて、単にtimestampと呼ぶ場合にはHLCを指しています。

### データ構造
具体的には、MVCCには任意のkeyについて以下のようなレコードが作成されます。
1. key => metadata
 - 本来のkeyにたいするデータにはmetadataが保持されています。metadataは最新のcommitされたデータのtimestamp(HLC)や、現在このデータをロックしているtransactionが記録されています。
2. key + HLC => value
 - 時刻HLCに書き込まれたこのkeyに対する値のバージョンが保持されています。例えば、key + metadata.timestampに対応するバージョンの値が現在コミットされている最新の値になります。注意すべき点として、データベースを運用していく中で、通常はあまり昔の値を参照しないという前提のもとに、古い値（transactionのタイムアウト*2秒以上前の値(configurable))は定期的に削除される為、すべてのバージョンが永遠に残るわけではないということです。

### keyのencodingと並び順
LDHTのkeyには任意のバイト列が利用できる一方で、versioned valueとして、keyとHLCの区切りがわからなければいけません(A)。さらに、rocksDBのseek機能を有効に利用する為に、任意のkey1 <= key2, HLC1 <= HLC2 に対して、key1 < key1 + HLC1 < key1 + HLC2 < key2 < key2 + HLC1 < key2 + HLC2 である必要があります(B)。この為に以下のようなエンコーディングを行っています。

- encode
 - 7byteずつ、つまり56bitを0x80 + 先頭から7bitずつとした8byte(7x8bits)にencodeする。byte列が終了した場合、次のbyteを0x00とし、終端記号とする。
 - 複数のbyte列をその境界が判別できる形で１つのバイト列にencodeする場合、後ろに続けて次のbyte列をencodeするだけ。
- decode
 - 先頭から0x80が立っているバイトをひと固まりとして読み出し、下位7bitx8byte分から7byteを生成する。8byte分集まらずに終端(0x00)が来た場合は、提供されたところまででバイトを生成する。
 - 終端の次にまだデータが残っている場合は、再度同様にdecodeを行う。

これが(A)の性質を満たすことはencodeの方法から明らか。(B)の性質を満たすことも、終端記号がかならず付加されること、またその終端記号があらゆるbyteの中でもっとも小さいものであることから明らか。(key1にたいするkey1 + 0x00はencodeされるので実際は0x00の部分も非0x00にencodeされる)




## データベース操作
LDHTではcockroachDBと同様にトランザクションあり・なしの両方でデータベース操作を行うことができます。トランザクションがある場合、既に述べたようにSI/SSIの２つの分離レベルを利用することができます。

### timestamp
LDHTでは先に説明したHLCを操作のタイムスタンプとして利用します。HLCは各ノードのlocal walltimeよりは大きい値になりますが、一方でlocal walltimeと大きく違わないことが期待されています。

### データベース操作について
- 書き込み操作
 - put/delete/merge/delete_range : 値を変更するもの(書き込み/削除/マージ/範囲削除)
- 読み出し操作
 - get/scan : 値を取り出す(単数/範囲指定)
- トランザクション操作
 - resolve_version : トランザクションが終了(end_txn)か、解決(resolve_txn)した場合に、その結果に応じてMVCCのmetaデータやversioned valueを更新します。終了した場合にはメタデータに含まれているtxnデータを無効にして、次のtxnが処理を行えるようにします。解決した場合には解決後のtxnデータでシステムデータに書き込まれているtxnデータを更新します。
 - heartbeat_txn : 初回ではシステムデータにtxnデータを書き込んで初期化します。その後heartbeatを受け取ったタイムスタンプを更新します。
 - resolve_txn : txnがconflictした時に幾つかの方法で自分のtxnが続行できるようにconflictしたtxnデータを更新します。
 - end_txn : txnのステートをcommit/abortに変更し、終了させます。

### transaction(TXN)がある場合
- 実行の流れ
 1. txnの中で、実際にトランザクションを開始しうるコマンド(データベースにversioned valueを書き込むコマンド)が成功した場合に、heartbeat_txnコマンドを使ってシステムデータ(TXNパーティション)にそのレコードをpendingステートとして書き込みます。同時に、トランザクション内で様々な操作を実行した結果発生した書き込みはそれぞれのkeyに対して、versioned valueとして書き込まれていきます。同時にtxnを開始した側はこのtxnが書き込みを行ったkeyのリストを更新していきます。end_txn後のresolve_versionを必要なkeyにたいして呼び出すためです。
 2. heartbeat_txnコマンドはその名前の通り、定期的に実行され、システムデータに書き込まれたtxnデータを更新します。そして、まだそのtxnが実行中か、また実行中の場合、そのtxnとconflictしたtxn'がどのようにconflictを解決するかを判断するのに利用されます。
 3. 書き込みの場合、自身のtimestampと書き込もうとするkeyに対して読み出し操作を行った他のtxnか、non-txnな読み出しのtimestampのうちもっとも大きいものにtimestampを更新します。
 4. 書き込みないし、読み出しの時にすでに存在しているtxnとconflictが起きた場合には、resolve_txnコマンドでそのconflictしたtxnの最新の状態を取得した上で、そのtxnをabortする(write/write conflict)か、timestampを更新して読み出し操作よりも未来のタイムスタンプにするか(read/write conflict)で、conflictを解消します。conflictを解消できない場合、conflictを解消しようとしたtxnがabortやpush_failエラーによってrestartします。conflictの原因とどのように解消されるかについて、詳細は[resolve txn conflict](https://github.com/umegaya/luact/wiki/luact%E3%81%AEdistribute-hash-table-%E5%AE%9F%E8%A3%85#resolve-txn-conflict)を参照してください。
 5. トランザクションが完了すると、明示的に、あるいは暗黙のうちにend_txnコマンドによってシステムデータに書き込まれているtxnデータの状態がcommit/abortステートに更新されます。タイムスタンプはトランザクション実行中に書き込んだkeyに対して読み出しを行った操作のタイムスタンプのうちもっとも大きいものに更新されています。end_txnコマンドが完了すると、クライアント側に処理が戻ります。（非同期的に最後のresolve_versionがおこなわれます）SSIの場合、txnが始まった時刻と実際のcommit時に使われるタイムスタンプを比べて、変わっている場合にはcommitが許可されません（txnがrestartします）。一方SIの場合は変化があってもそのままcommitされます。
 6. 実行中にクラッシュなどでそのままになったtxnはheartbeat_txnが停止するため、最終的には他のtxnがそのkeyを操作する際にresolve_txnなどで破棄されることになります。

#### resolve txn conflict
- 現在あるtxnによってcommitされようとしているversioned value (MVCCのmetadataのtxnのtimestampを持ったversioned value)をこのsectionではintentと呼びます。
- restart時に再設定されるpriorityをrestart(priority: new priority)のように記述しています。timestampも再設定されるのですが、その選び方については[new timestamp on restart](https://github.com/umegaya/luact/wiki/luact%E3%81%AEdistribute-hash-table-%E5%AE%9F%E8%A3%85#new-timestamp-on-restart)を参照してください。

1. readerが読もうとしたkeyに自身のtimestampより充分大きなtimestampをもったintentが設定されていた
 - これはconflictではなく、readerは自身のtimestampに最も近い過去のversioned valueを読み出すことになります（あまりに古い値はgcによって削除されているため読めないかもしれない）
2. readerが読もうとしたkeyに自身のtimestampより充分大きくない(がreaderのtimestampよりは大きい)timestampをもったintentが設定されていた
 - txnには許容できる最大のclock skewを現在のtimestampのwalltimeに加えたものがmax_timestampとして設定されています。
 - もし読み出そうとした値のintentのtimestampがreader's timestamp <= intent's timestamp < reader's max_timestampの場合、この書き込みは絶対時間において、readerの読み出しより前に起こった可能性があるため、ts_uncertaintyエラーによってtxnがrestart(priority: no change)します。
3. readerが読もうとしたkeyに自身のtimestampより古いtimestampを持ったintentが設定されていた
 - resolve_txnを呼んで、intentのtxnのstateとtimestampを調べます
 - intentのtxnがcommitされていた場合(txnがvalidでwrite intentは残っているためabortはされていないはず）、この値はすでにcommitされているため、intentの値を読むことができます(resolve_txnは成功する)
 - commitされていない場合はtimestampをreaderのtimestampより未来に動かすことによって、この値を無視して１つ前の値を読み出すことができますが、それにはいくつかの条件があります。
 - commitされてなくて、intentのtxnがSIの場合、timestampを未来に動かすことは自由に行えます(timestampが変わってもintentのtxnはSIなのでそのままcommitできるため)
 - commitされてなくて、intentのtxnがSSIの場合、priorityを比較して、readerのpriorityが高い場合にのみ、timestampを動かすことができます。priorityが低い場合、この操作はpriorityが高いtxnをabortさせてしまうことになる(SSIなので）ため許可されず、txn_push_failによってreaderがrestart(priority: max(new random priority, conflicting txn’s priority - 1))されることになります。
4. writerが書こうとしたkeyにcommitされていないintentが設定されていた
 - resolve_txnでコミットされていないintentをabortしてconflictを解決しようとする(priorityが高ければ成功する)。失敗した場合はpush failでrestart(priority: max(new random priority, conflicting txn’s priority - 1))、成功した場合はresolve_txnでintentが削除されます。
5. writerが書こうとしたkeyにcommitされたintentが設定されており、writeのtimestampよりも大きいtimestampになっていた
 - write_too_old_errorで即restartされます。commitされたintentもresolveされていないintentとして扱われるためです。
6. writerが書こうとしたkeyにより大きなtimestampで読み出しが行われていた
 - writerのtimestampは読み出されたtimestampより大きなものに設定されます。これは最終的にはwriterがSSIのケースでtxnをrestartさせます。

#### new timestamp on restart
- 以下の番号は、[resolve txn conflict](https://github.com/umegaya/luact/wiki/luact%E3%81%AEdistribute-hash-table-%E5%AE%9F%E8%A3%85#resolve-txn-conflict)のcase番号と対応しています。
- 2 : intentの(conflictした)timestampとreaderのtxnのmax_timestampのうち、小さい方の値を利用します。もしconflictしたtimestampが小さい場合、それより大きい最小のtimestampを新しいtimestampとします。もしmax_timestampの方が小さければ、その値をそのまま新しいtimestampとして利用します。
- 3, 4 : conflictしていたtxnのtimestampが現在のreader/writerのtimestampより大きければ、それより大きい最小のtimestampを新しいtimestampとして利用します。
- 5 : commitされたintentのtxnのtimestampが現在のwriterのtimestampより大きければ、それより大きい最小のtimestampをresolve txn conflictの

### TXNがない場合
- 実行の流れ
 1. 単体のデータベース操作として実行されます。
 2. 書き込みの場合、自身のtimestampと書き込もうとするkeyに対して読み出し/書き込み操作を行った他のtxnか、non-txnな読み出し/書き込みのtimestampのうちもっとも大きいものにtimestampを更新します。TXNがある場合と異なるのは、書き込み操作のタイムスタンプもチェックするところです。
 3. txnがないため、conflictするとそのままエラーで終了します。

### 範囲があるコマンドの場合
- 範囲が１つのrangeに収まる場合
 - TXNがある場合でconflictが起きた場合に複数のkeyに対してresolve_txnを呼ばなければならない点が異なりますが、それ以外は同じです。
- 範囲が１つのrangeに収まらない場合
 - 1つのrangeに収まる単位で範囲を分割してリクエストを行い、呼び出し側に対して透過的に結果をマージします(戻り値の型によりある程度汎用的にはマージされますが、基本的にはコマンドの戻り値の仕様に依存しており、コマンドが増えればあたらしいマージ方法を実装する必要があるかもしれません。)TXNがない場合は分割されたそれぞれのコマンドは同じように処理されます。TXNがある場合も同様で、分割した全部のコマンドがTXNの一連の操作となるため特別な処理は行っていません。




## range
上記のデータベース操作の説明については、それが単一のノードで行われるかクラスタリング環境で行われるかは関係がありませんでした。実際の運用では概要で説明したように、上記のデータベース操作はscalabilityとhighly availabilityのため、rangeというデータ構造に分散されて行われます。

### 構造
- rangeは[start_key, end_key, kind, replica_size, replica_available, [replica_set]]という構造を持っています。

- start_key/end_key : [start_key, end_key)という範囲を受け持つことを表します。
- kind : rangeが管理する実データはユーザー定義されるものも含めて物理的にrocksDBの別のcolumn_familyに格納されます。そのcolumn_familyを表すidとして使われます。詳細は[kindの詳細]()を参照してください。
- replica_size : [raft]()でreplicationを行うreplicaの数。2F + 1だとF failureに対してtorelantになります
- replica_available : 現在利用可能なreplicaの数。replica_available == replica_sizeとなるまで、raft leaderはreplicaを追加します。
- replica_set : replicaの位置を表す。replica_set[0]がleader

- start_key <= k < end_keyを担当するrangeを以下range[start_key, end_key)と記述します。 

### 読み書きの分散(scalability)
- LDHT全体のkey range [min, max)に対し、[min, end_key1), [end_key1, end_key2), ..., [end_keyN-1, end_keyN), [end_keyN, max)という形でrangeを用意し、LDHT全体のkeyの範囲を被覆しています。
- end_keyK <= key < end_keyK+1というkeyにたいする操作はrange[end_keyK, end_keyK+1)に送信されます。
- key/valueが多い区間を十分細かいrangeに分割することで任意の数のレコードの読み書きについて各ノードの処理能力を超えないようにすることができます。

### ノード故障への対応(highly availability)
- replica数が2f + 1(configurable)の[raft consensus algorithm](https://raftconsensus.github.io/)を利用することにより、任意のrangeに対して、そのraftにおけるreplicaを保持するノードf台が故障したとしても残りのノードが正常にリクエストを処理することが可能です。
- 一方network partitionが発生した場合にはminority half側のnodeはリクエストに失敗します(== highly availablity)

- LDHTのraftは[hashicorp/raft](https://github.com/hashicorp/raft)を参考にしています。cockroachDBで使われている[etcd/raft](https://github.com/coreos/etcd/tree/master/raft)を利用しなかったのは、etcd/raftはオリジナルの[paper](https://ramcloud.stanford.edu/raft.pdf)からの改変が大きく、うまく動かない場合に正しさを検証するのが大変だと感じられたからです.

### gossip(scalability, highly availability)
- cockroachと同様に、meta1 range (root range)データや, 設定の変更等々についてはクラスタ全体にbroadcastする必要がありますが、ノード数の増加に対して通信負荷が高々log N程度でしか増加しないように、gossip protocolによってbroadcastを実現しています。
- 同時にcluster memberlistの変更の検出もgossipによって処理しています。

- LDHTのgossipは[hashicorp/memberlist](https://github.com/hashicorp/memberlist)を参考にしています。

### kindの詳細
- cockroachとは異なり、meta1, meta2は下記のレイアウトでkeyを管理しています。
- txn/vid/vid_state/user keyからmeta2へのmappingは string(kind.prefix)+key. meta2からmeta1は無変換
- kindがそのままprefixになるのではなく、kindからkind configのprefixに一旦mappingが挟まります(eg. txn_kind = 3 => txn_prefix = 1)

```
[\0, \1) : un-splittable system keys (configuration) => つまり全てroot rangeのノードに保持される
 [\0\0, \0\1) : kind (独立したdhtを管理する単位)の名前   \0\0 + numerical id => kind name これによってnumerical id (within 1byte)が予約される
 [\0\1, \1  ) : reserved

[\1, \40) : splittable system keys => 数の多いconfiguration, あるいはtxnのいらないユーザーデータ
 [\1, \2 ) : txn (分散トランザクションの管理情報) のmeta2 ranges \1 + key, non-transactional
 [\2, \3 ) : vid (仮想アクターのidと物理アドレスのマッピング) のmeta2 ranges \2 + key, non-transactional
 [\3, \4 ) : vid state (仮想アクターの永続化される状態,{vid+key}と{value}のマッピング) のmeta2 ranges \3 + key, transactional
 [\4, \40) : reserved

[\40,\ff) : splittable user keys (max 180)
 [\40,\41) : user data : category 1のmeta2 ranges \40 + key
 [\41,\42) : user data : category 2のmeta2 ranges \41 + key
 ...
 [\fe,\ff) : user data : category 180のmeta2 ranges \fe + key
```




## rangeへの操作

### split
- あるrangeが受け持っているkey/valueのデータ量が閾値(configurable)を超えた場合に、LDHTはrangeを分割し、おそらくrebalanceすることで負荷を分散します。

### merge
- あるrangeが受け持っているkey/valueのデータ量が閾値(configurable)を下回った場合に、LDHTはそのrangeを同じノードのリーダーシップを保持しているrangeと結合することで冗長なraft groupを減らします。

### rebalance
- あるノードが受け持っているrangeの数が多すぎる場合に、LDHTはそのノードのいくつかのrangeを他のノードに移動させることで負荷を均等にします。
- おそらく、転送先ノードをreplica_setに追加 => 完了したら転送元ノードをreplica_setから削除という形になるはず。
- cockroachがうまくいってないのは転送元ノードがそれをcoordinateしないからのような気がする。

