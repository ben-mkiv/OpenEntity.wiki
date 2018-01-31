![Entity Controller](https://i.imgur.com/TPC550E.png)

# Entity Controller
OpenComputer Component

### features:
* access to move functions (requires [Authority Interface](Interface_Authority))
* set custom entity name (requires [Authority Interface](Interface_Authority))

### teleport methods
access to teleport functions (requires [Teleport Interface](Interface_Teleport))

* (boolean) `entityController.teleport(x, y, z)`
* (integer) `entityController.getFuel()`
* (integer) `entityController.getRange()`
* (boolean) `entityController.canTeleportMultidimensional()`