#### what is actorize? 
actor need to have actual object independent properties

- uuid
- linked actors

so we need to invent the way to give above properties to any object user wants to be being actor.

that is 'actorize'.

#### desired behavior of actorize
- uuid, linked actors can be accessed from actorized object itself (through object code basically do not care about actor) these properties should be appear as its value implicitly. (see below example)
```
-- myactor.lua
local create_my_actor = function (name)
 return {
  name = name,
  -- its ok access with some API like actor.property_of(t, 'uuid')
  foo = function (t) print('foo', name, t.__actor) end,
  bar = function (t) print('bar', name) end,
 }
end
local actor_ref = actor.new(create_my_actor, 'bob')
actor_ref:foo() -- prints like 'foo bob 00001001:0004ea83:c0a84e0a'
```

#### lua objects to be an actor
- table
- cdata
- userdata
