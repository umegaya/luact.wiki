#### id uniqueness : rant
- uuidをつかう
 - サイズがでかい(16byte)
 - 付加的な情報が全く得られない
- ip, thread idとincrementする値から生成する
 - 4 + 4 + 4で12byteぐらい？
 - ip addressとかとれたらちょううれしい
 - しかもip addressは実際には省略できるので6byteの通信ですむ(そのactorにメッセージを送る場合のみ）
 - 一旦あるノードが離脱した後、立ち上がった新ノードとの間でipがかぶる可能性は捨てきれないが問題ないか
  - 揮発性であれば問題はないが...
  - idを何かに使われると死ぬ(まあ公開しなければいいのだけれど)
 - 2^32以上コアのあるノードができると動かない(本当にそうなるだろうか）
  - windows server 8は640コアまで対応らしい
  - 4000コアぐらいでよくはないか。
 - 1スレッドで2^32以上同時にアクターが作れない
  - すぐなくなるアクターを作らない気がするのでこの制限は突破できそう
  - というかluaJITのメモリ制限を考えると2^32はありえない。
  - 2^20ぐらいでも十分

### id uniqueness : conclusion
```
//compact version
typedef union luact_id {
  struct luact_id_data {
    unsigned int addr:32;
    unsigned int serial:20; //upto 1M actor
    unsigned int thread_id:12; //upto 4k core
  };
  char p[0];
} luact_id_t;
//fat version
typedef union luact_id {
  struct luact_id_data {
    unsigned int addr:32;
    unsigned int serial:28; //upto 250M actor
    unsigned int thread_id:20; //upto 1M core
  };
  char p[0];
} luact_id_t;
```

### actor messaging protocol
```
-- compact version
[actor id (4byte)][message type(2byte:cdata only) or message name(string)][msgid(2byte)][arg1]...[argN]
-- fat version
[actor id (6byte)][message type(2byte:cdata only) or message name(string)][msgid(4byte)][arg1]...[argN]
```

### exchange actor method table (only for cdata actor)
- because cdata's metatable cannot be changed, exchange method table and communicate with number, is far more efficient than sending actual method name
- other actor, also good idea to apply same system instead of restrict changing metatable
- but need to distinguish which type of actor