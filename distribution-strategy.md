### distribution strategy
#### luactではrequireされるmoduleの単位で分散、スケーリング、フェイルオーバーを管理する
- 1スレッドで１つのモジュールを動かす
 - IOインテンシブなモジュールの場合は１ノードで１スレッドだけという制限があってもいいかもしれない
- あるモジュールが動いているスレッド全体で１つのスレッドをリーダースレッドとして選出しておく
- モジュールはcapacityというnumberを返す関数が実装されている必要がある（ない場合はスケールしない)
 - capacityはリーダースレッドでのみ定期的に（１秒？）呼び出される
- capacityはそのモジュールが必要としているCPUコア(スレッド)の数を表す。(リモートマシンのものであってもよい)
- 現在あるモジュールが動作しているCPUコア数の合計よりcapacityが大きい場合、CPUコアが足りないということ。
 - あいているCPUコアがある場合、そのノードで１つスレッドを立ち上げてモジュールを動かす 
 - CPUコアがもうあいていない場合、アプリケーションが自分で新しいノードを立ち上げCPUコアの数を増やす
- 同様に、必要なCPUコアが今moduleが動作しているCPUコアの数と比べて十分少ない場合はcompaction(稼働量が少ないノードからmoduleを引き上げてなにも動いてない状態にしてから落として、ノード数を減らすこと)も行なう
- あるモジュールに対して、利用しているCPUコア=(thread)が増えたらモジュールのscaleupが呼ばれる
 - たとえばKVSでメモリが足りなくなったら新しいノードを追加してCPUコアを増やし、scaleupの中でそちらにkey-valueを分散するなど
- CPUコアが減ったらdegradeが呼ばれる
 - KVSの例で言うと、degradeの中ではkey-valueをrebalancingする必要があるだろう

#### node group:背景
- 上記の前提で、本来、luactによるアプリケーションは単一種類のノードによって構成されるべきである
 - それにより内部で使うモジュールが最大限スケーリングできる（どのノードでも動くため）
 - dbを使うアプリであれば、すべてのノードでdbを動くようにしてどのノードにもdb用のmoduleを割り当てられるようにするべき
- しかし、fusion-IOのような高価なハードを使う場合、それが難しいことがある
 - 全台にfusion-IOを積むなんてお金がかかりすぎてできない
 - high memory instanceは高いので全部をそれにはできない。もしくは全用途に使えるようにする場合、diskもCPUもメモリも最大スペックにしなくてはいけないのがつらいとか
- 適材適所でノードの性能はコントロールされるべき。かもしれない
 - db系モジュールはdb用ノードのクラスタでしか動かない
 - app server系モジュールはapp用ノードのクラスタでしか動かないとか。

#### node group:仕組み
- モジュールないしアプリケーションごとにroles.luaというファイルを作って内容を記述しておく。
- いくつかの"role"を定義して、アプリケーション内で使うmoduleと関連づけることができる。
- roleにはクラウドプロバイダごとにどういうスペックで、どういったソフトウェアがインストールされるか、が定義されている。	
- roleと関連づいたmoduleはそのroleの定義によって作成されたノード上でしか動かない（スケールアップが必要かどうかの判定で利用するCPUコアの数は指定のrole上のCPUに限られる）

#### node group:定義方法
``` lua
{
	cost_limit = {
		monthly = "$1000",
		-- or
		yearly = "¥1000000",
		dayly = "$30",
	},
	provider = {
		aws = {
			image = "amzn-ami-pv-2014.03.rc-0.x86_64-ebs",
		},
		gce = {
			image = "???",
		},
	},
	me = "web",
	db = {
		strict = true,
		properties = {
			memory = 32*GB,
			core = 4,
			disk = 1*TB,
		},
		provisioner = {
			tool = "docker",
			file = "./provision/db/Dockerfile",
		},
	},
	web = {
		nodetype = {
			aws = "t1.micro",
			gce = "i dont know",
		},
		properties = {
			memory = 8*GB,
			core = 8,
			disk = 160*GB,
		},
		provisioner = {
			tool = "docker",
			file = "./provision/web/Dockerfile",
			-- or
			image = "umegaya/luact",
		},
	},
}
```

#### node group:動作
- 自動でのノードの増減についてはroles.luaのキー単位で管理される。
 - すべてのモジュールについて、外部から必要なノードタイプを設定できる。(デフォルトは、そのモジュールのroles.luaのテーブルの'me' に対応するノードタイプ。)
 - システムは各モジュールのcapacityを定期的に呼び出す。返り値の数字は、そのモジュールが必要とする種類のスレッドの必要数、として解釈される
- ノードを立ち上げる必要があったとき、ノードのスペックは以下の順で検索される
 1. nodetypeというキーがあった場合。対応する値がテーブルで、現在動作しているprovider(aws/gce/linode/...)名に対応する値があり、それが文字列の場合それを作成するノード種類として利用する
 2. 上記以外の場合、propertiesのmemory/core/diskのそれぞれについて、スペックがそれを上回るものを利用可能なノード種類一覧から探す。
 3. 1,2で見つからない場合。strictがtrueならエラーになる。そうでないなら、一番近いものを使う。
 4. 新しいノードを追加する場合の全体でのcostを再計算して、cost_limitを超えるなら失敗する
- 次にノードの初期化を行なう(provisioning)。
 - provisionerのtoolとfile(もしくはimage)を使って初期化する
 - dockerfileがあればdockerfileで、もしくはdockerhubのimageが指定されていればそれが利用される。