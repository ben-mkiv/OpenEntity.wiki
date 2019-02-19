![Entity Controller](https://i.imgur.com/TPC550E.png)

# Entity Controller
OpenComputer Component

### authority methods
```lua
entityController.moveXYZ(Double:x, Double:y, Double:z) -- (absolute path finding)
entityController.move(Double:x, Double:y, Double:z) -- (relative path finding)
entityController.setName(String:name)
```

### hotkey methods
```lua
entityController.getHotkeys()
entityController.setHotkey(Integer:slot, String:name)
``` 

### teleport methods
access to teleport functions requires [Teleport Interface](Interface_Teleport)
```lua
entityController.teleport(Double:x, Double:y, Double:z):boolean
entityController.teleport(Double:x, Double:y, Double:z, Integer:dimensionID):boolean
entityController.getFuel():integer
entityController.getRange():integer
entityController.canTeleportMultidimensional():boolean
```