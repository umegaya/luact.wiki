## bootstrap as cluster node overview
### join gossip cluster
1. if this node is origin node (first node for this cluster)
 1. set node list to only itself, proceed to 2
2. non-origin node, wait for receiving response from at least one another gossip node
 1. send multicast to specified port for gossip and wait for response
 2. if timeout, shutdown
 3. if received, set node list to received list, proceed to 2

### after receiving node information from other gossip node(s), start main loop
1. this node will keep on receiving cluster membership (or arbiter information) change

### arbiter object will be set up when:
1. this node is origin node. it create first arbiter for DHT module and join itself as replica set. 
2. another node required this node as a part of its replica set of DHT (another node message this node to create arbiter object)
3. like 1., when this node need consensus system. (but most case using DHT(and cas) is enough)
 1. this node create *own* arbiter and join itself and other nodes (will be taken from node list which provided by gossip) as replica set.

### Q&A
1. if existing cluster has module X, which required DHT for keeping consistency of nodes which load module X, and newly booted node try to start module X, what is happen? 
 1. module X initialization in newly booted node, will be pending before initializing gossip membership of cluster. (inside of require 'DHT module', it will blocked until gossip cluster initialization done.)
 2. after membership of cluster is initialized, you have a root replica nodes for DHT, then you can know replica nodes which take care of target keys of DHT.
 3. then X will initialized.

### requirement for arbiter & gossip
1. arbiter: it can be boot with only 1 node
2. gossip: it must contains root node of DHT