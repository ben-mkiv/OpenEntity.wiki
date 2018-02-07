![Entity Controller](https://i.imgur.com/TPC550E.png)

# Entity Controller
OpenComputer Component

### authority methods
* `entityController.moveXYZ(x, y, z)` (absolute path finding)
* `entityController.move(x, y, z)` (relative path finding)
* `entityController.setName("potato")`


### teleport methods
access to teleport functions requires [Teleport Interface](Interface_Teleport)

* (boolean) `entityController.teleport(x, y, z)`
* (boolean) `entityController.teleport(x, y, z, dimensionID)`
* (integer) `entityController.getFuel()`
* (integer) `entityController.getRange()`
* (boolean) `entityController.canTeleportMultidimensional()`