how to start dht cluster
==========================

## overview
- dhtがなければgossip/raftは動かないようにする
- 逆にdhtを使わない場合はclusterとしてbootstrapしない
- dht.initialize中にgossipをbootしたり、raft groupを作ったりする
- 以下の４パターン
 - primary nodeのprimary thread
 - primary nodeのnormal thread
 - normal nodeのprimary thread
 - normal nodeのnormal thread

## details of each case
#### primary node/primary thread
- dht用のgossip groupにjoinする。
- root(meta1) rangeおよび、meta2, vidの最初のrangeを作成する必要がある
- rangeの作成の一環として自分のスレッドでraft objectを作成する(meta1/meta2/vid)
- root_rangeのreplicaはprimary node/primary threadが変更する。gossip経由で新しいノードの追加が通知された時にreplica数が足りなければ追加する
 - 実環境で動作させる場合にはmachine_idが異なるノードを選ばなければいけない。テストでは同じノード上の別スレッドでもいい

#### primary node/normal thread
- dht用のgossip groupにjoinする。
 - この際、primary threadと順番が前後する可能性があるが、primary threadのgossipのinitializeを待つ必要があるだろう。
- joinすると、root_rangeの情報が得られるので、保持する。
 - 一応このスレッドはこれで動き出す
 - dhtへの操作が有効になるためには、その後root_rangeのreplicaの数が、primary node/primary threadによって変更されて、NUM_REPLICAを超えるまで待つ必要があるだろう。

#### normal node/primary thread, normal node/normal thread
- primary node/normal threadと同じでもいい気がする
 - すでにprimery node/primary threadが立ち上がっているので、initializationは待たなくてもいいと思う

## more efficient bootstrap sequence
- primary node/normal threadはprimary threadのroot rangeを参照できるのでgossipを待たなくてもいい？
 - ダメだろ。gossipはアクティブになってないとmembership changeが検出できない
 - 結局gossipを待ったほうがいい
