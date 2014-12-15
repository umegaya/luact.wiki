## bootstrap as cluster node overview
### join gossip cluster
1. if this node is origin node (first node for this cluster)
 1. set node list to only itself, proceed to 2
2. non-origin node, wait for receiving response from at least one another gossip node
 1. send multicast to specified port for gossip and wait for response
 2. if timeout, shutdown
 3. if received, set node list to received list, proceed to 2

### after receiving node information from other gossip node(s), start main loop
1. this node will keep on receiving cluster membership change

### arbiter object will be set up when:
1. this node is origin node. it create first arbiter in cluster and join itself as replica set. 
2. another node required this node as a part of its replica set (another node message this node to create arbiter object)
3. like a, when this node need consensus system. (but most case using DHT(and cas) is enough)
 1. this node create *own* arbiter and join itself and other nodes (will be taken from node list which provided by gossip) as replica set.