### access control?
- inside cluster, any access to any actor permissible (any poison is not harmful for itself).
- how to prevent illegal access from external place?

### solution
- based on [supervise tree](https://github.com/umegaya/luact/wiki/supervise(or-failure-detection-and-recovery))
- only actor in supervise tree can access from external place
- if some method name included in actor's table which index name is "__protected", such an access from external is prohibit (method not found)

``` lua
-- actor definition
actor = {
  -- it can be called through any listener
  public_method = function ()
      return "call public method!"
  end,
  -- it cannot be called from external because of below settings in "__protected" table
  private_method = function ()
      return "hmm, private method seems to be called"
  end,
  __protected = {
      "private_method",
  },
}


```