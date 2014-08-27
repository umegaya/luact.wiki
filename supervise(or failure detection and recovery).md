### supervising model
- based on [Orleans](http://research.microsoft.com/pubs/210931/orleans-msr-tr-2014-41.pdf)?
 - but its optional
- its provided as directory service which each path is actually actor name.
```
 ssh://service.com:8008/
 +- /fs
     +- /fs/hoge.txt
     +- /fs/bar.txt
 +- /user
     +- /user/id0001
     +- /user/id0002
```
- each actor name represents single actor or actor pool (supervise group)
- entire directory service is represented as implementation of DHT (key: path name, value: address of actor)
- actual actor is stored in one or more nodes in the cluster (refer DHT's value to know location)
- supervisor *assures* accessibility to each actor

### failure detection
- if connection to some node is closed, node is marked as failure.
 - and our actor id definition assures all the actor id created by the node, will be invalidate.
 - then message to previous actor will cause error "actor not found", then new actor for it, created by supervisor.
- if actor causes fatal error, it dies immediately, and removed from actor lookup table.
 - then message to previous actor will cause error "actor not found", ...

