``` lua
--
-- example1.lua
--

local data = {
	f1 = function (x)
		return x + 100
	end,
	f2 = function (x, y)
		return x * y
	end
}

local a1 = luact(data)
a1.f1(1) --> 101
a1.f2(3, 2) --> 6



--
-- example2_module.lua
--

return {
	g1 = function (x, y, z)
		return x + y + z
	end
}



--
-- example2.lua
--

-- assigned node receives contents of example2_module.lua and eval this
local a3 = luact('./example2_module.lua')
a3.g1(1, 2, 3) --> 6


-- assigned node try to install example2_module by using luarocks
local a4 = luact('example2_module')
a4.g1(1, 2, 3) --> 6


-- assigned node try to install example2_module by using git clone (any git repo can be used.)
local a4 = luact('https://github.com/umegaya/example_module.git')
a4.g1(1, 2, 3) --> 6
```