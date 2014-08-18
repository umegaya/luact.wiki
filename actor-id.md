### id is difficult
- uniqueness
 - sometimes it has 'time-limit' eg. twitter snowflake
- generation throughput
- informative
 - eg. user can know where, when, how actor created from its id?

### luact id architecture
#### requirement
- express real location of actor
 - which node, thread has its body?
- unique for all *single* luact cluster
 - not unique for multiple luact clusters
 - if 2 luact cluster need to communicate through actor, give a global name for it, like erlang's global registration. (greatactor@greatservice.com)
- lock-free and generate independently (at luact worker thread level)
 - its ok that some limited throughput on single worker thread.

#### format
- following 96bit ID
```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-----------------------+-------+-------------------------------+
|   Thread id (12bit)   | msec from first cluster member launch |
| upto 4k core per node | (like twitter snowflake but 42 bit)   |
+-----------------------+ - - - - - - - - - +-------------------+
| when this actor is created.               | sequence number   |
|                                           | (10 bit)          |
+-------------------------------+-----------+-------------------+
| cluster ipv4 address                                          |
+-------------------------------+-------------------------------+
```

#### it satisfies requirements?
- express real location of actor
 - => thread_id and cluster ip address
- unique for all *single* luact cluster
 - with limited through put (1000 actor/msec), its unique by the definition.
- but if same ipv4 address is assigned after some node is shutdown?
 - because timestamp never overwrapped between old and new node which has same ip, its still unique.
- lock-free and generate independently (at luact worker thread level)
 - no global shared resource for creating id, (thread_id is decided at first time thread launch) its no locking for creation.

### global id
- id which allows to access actors in some luact cluster *from* outside of cluster.

#### format
```
schema://name_of_actor@hostname.of.luact.cluster.com:portnum
```

#### access control
- basically all actor can access through all listener of node.
- buf if actor is given *global* name like above, access to the actor limited to the message through listener on *portnum*.

#### how it distinguished from normal (local) actor id?
- hmm, difficult problem.
- string or binary (if we use latest msgpack format)

#### 