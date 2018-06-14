![Entity Controller](https://i.imgur.com/TPC550E.png)

# Entity Controller
OpenComputer Component

### authority methods
* `entityController.moveXYZ(x: double, y: double, z: double)` (absolute path finding)
* `entityController.move(x: double, y: double, z: double)` (relative path finding)
* `entityController.setName(name: string)`


### hotkey methods
* `entityController.getHotkeys()`
* `entityController.setHotkey(slot: number, name: string)` 

### teleport methods
access to teleport functions requires [Teleport Interface](Interface_Teleport)

* (boolean) `entityController.teleport(x: double, y: double, z: double)`
* (boolean) `entityController.teleport(x: double, y: double, z: double, dimensionID: number)`
* (integer) `entityController.getFuel()`
* (integer) `entityController.getRange()`
* (boolean) `entityController.canTeleportMultidimensional()`