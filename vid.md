### vidとは
Orleansは外部からアクセスされるactorについて、クライアントが直接actorが存在するノードにアクセスしてメッセージングするのではなく、仮想的なidから実際のactorが存在するノードへリクエストを転送することで、actorがクラッシュした際のfailoverを容易にしている。luactでもこのシステムを拝借しており、この仮想的なidをluactではvidと呼んでいる。luactで公開されたシステムの外部へのinterfaceはvidと、それに実装されたメッセージである。

### vidのフォーマット
```
(schema)+(serde)://(hostname):(port)/(actor path (contains/))
```

- schema : データを伝送するためのプロトコルを表す。tcp,udp,ssl,http,spdyなど。任意のバイト列を送信することができればいいので、純粋にtransport層のプロトコルというわけではない。
- serde : どのようなデータがどのような形でフォーマットされているかを表す。json/msgpack/protobufなど。serdeモジュール群によって処理されて、luactの内部messagingプロトコルに変換される。注意して欲しいのはデータの論理的なフォーマットも完全に決まっているわけ ではないこと。serdeモジュールを介してluactのmessagingプロトコルに変換できればなんでも良い。
- hostname,port : vidが存在しているホスト名とlistenしているポート番号。IPでなくてもいい（DNS roundrobinを使ったload balancingなども行なえる）
- actor path : クラスタ内でユニークでなければいけない仮想的なactorを表すid. 
- 我ながらCORBAにとてもよく似ている。

### vidの実装について
- vidと実際のuuidの対応関係がなくてはいけないため分散hashtable(dht)を実装する必要がある。
- vid => uuidの変更(actor moving)はuuidがクラッシュしてなくなる or uuidをホストしているノードが死んだ or ノードが追加された場合に起こる

### dht
- actor.registerで作成と登録の両方を行う
- requirement:どのノードがそのactorを受け持つか決める(consistent hash?)
 - 他のノードは対応するvidへのアクセスが来た場合に受け持ちノードを決めるアルゴリズムと同じアルゴでどのノードにactorのidを問い合わせればいいかを決定し、問い合わせを行う。結果はローカルにキャッシュされる
- requirement:actorの作成に使ったパラメーターはactorを担当するノードとあと幾つかのノードに分散して保持されている必要がある。(ノード及び、actorがクラッシュした時の再作成のため）
- requirement:あるノードがクラッシュした場合、そのノードが担当していたactorのmetadataを新しいbackupにコピーしておく
- consider:metadataの仕組みを応用して、actorの保持している変数のうちいくつかをreplicaでも同期させておくと状態をもったactorが状態を維持したまま復旧できるかもしれない。

### actor moving
- 以下の３つのケース
- uuidのクラッシュ(superviseされていればほとんど起きないかもしれない）
 - そのノードが再作成を行い、dhtへの再登録を行う(superviseで再作成されない場合、uuidの値は変わる可能性がある）
- uuidをホストしているノードが死んだ
 - requirement:最低でも１つのノードが１秒程度でクラッシュに気づくようにしたい。
 - ただ、そのuuidへのメッセージがいつか失敗するはずなのでそれで検出される
 - actor_not_foundで失敗した時にその時のnode listから新しく場所を選んで作成される。(yay!!)
- ノード（たち）追加
 - requirement:double hash space的なtechnicを使う？
 - 新規追加されたノードを加えたdhtを作り、必要なデータ(metadata)のコピーを行う。
 - コピーが完了した時点で、全ノードのdhtを新しいものに差し替える

### requirements:
- メンバシップの管理
 - 速やかにノードの追加と削除が全てのノードに通知される（すごい台数であっても）
 - gossipがどのくらいのスピードで通知されるか
- replication
 - 最低でも3ノードがコピーを保持する
- failover, join new node
 - リーダーの選出が必要
 - リーダーがfailover時のmetadataのコピーとjoin new nodeの時のdht更新をkickするほうがよい。
=> つまりscalableでlow latencyな分散kvsが必要

### implementation details
- cockroach dbのようなkeyのrange単位でデータの集合を保持するアーキテクチャー
- node => store => range
- range自身が（ノード数によって）複数個のコピーを保持する。またreplicaとなるノードも決める。
 - replicationはpaxosで書き込み操作をログとしてブロードキャストすることで行われる。replicate数はconfigurable
  - トータルの書き込み結果は単一のkvとして保持される。
  - 時々logのcompactionを行いメモリの削減を行う。
 - paxosによるconsensusにjoinするnodeがreplicaになる。range単位なので数が多くならないのがミソ
 - paxosで一個一個のwriteを行うとどのくらい遅いのか。遅い場合multi-paxosなどで解決できる問題かは不明。multi-paxosよく知らね。
- nodeの追加/削除はgossip protocolでpropagateされる。
- rangeの配置をどのように決めるか
 - start_range+end_rangeの文字列表現から、consistent-hashで決める
  - pros: keyからどのノードにアクセスしに行くか、通信なしに決定する。replicaとなるノードも自動的に決まる。
  - cons: nodeの追加ごとにrangeのrebalancingが走らなくてはならない。また、splitが発生した場合、consistent-hashの仕組みを考えると、rebalancingによっていままでrangeが存在していたnodeには一つもreplicaが存在しなくなることが多いと考えられ、コピーが大量に発生すると考えられる。
 - (replica数が足りない or range split)以外では基本的にreplicaを変えない。
  - pros: splitが少なくて済む。通常運転ではsplitされるまで追加されたノードが使われない（良い点）
  - cons: keyからどのノードにアクセスするか、のために通信が必要？（グローバルなnode-rangeのlookupをpaxosで管理すればいいのかもしれない。しかし、それはそれで重そう）通常運転ではsplitされるまで追加されたノードが使われない（悪い点）, コピー先をどうやって選ぶか。
- 個人的にはconsistent hashingしない方向で考えたい。
- コピー先をどう選ぶか
 - rangeの数が均等になるように選べればいいようにしたい(あとはlatencyで）
 - splitの条件を調節することでrange単位の負荷を均等にできればそれでいいはず
- 選択のための情報の通知
 - gossip


### implemenation schedule
- in pulpo

 1. paxos (for static nodes)
 2. udp
 3. gossip
 4. paxos + gossip (running paxos with changing membership)

- in luact

 5. store, range
 6. read, write-update
 7. generic scaleup/degrade system for each module
 8. automatic scaleup and split

