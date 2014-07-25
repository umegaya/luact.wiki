```
luact/
 ext/
  pulpo/     # thread, network IO
  ffiex/     # affinity to C code
  lua-aws/   # cloud management
  lmsgpack/  # msgpack 
  dkjson/    # JSON
 actor.lua   # actor definition
 buf.lua     # network IO buffer
 init.lua    # main module declaration
 router.lua  # routing message to corresponding thread
 session.lua # session to local thread/remote node
 serde.lua   # serialize/deserialize
 worker.lua  # luact worker 
test/
 basic.lua   # basic test
```   