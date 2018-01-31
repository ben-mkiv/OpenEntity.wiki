# Teleport

allows teleporting of entities.

Enderpearls act as fuel and can be inserted through the GUI.

The cost of a teleport is 1 ender pearl for 16blocks. while the distance is currently limited to 128 blocks in the same dimension.

### OpenComputers Functions

to use the teleport functions with OpenComputers you need a [Entity Controller](OpenComputers_Upgrades_EntityController)

* (boolean) `entityController.teleport(x, y, z)`
* (integer) `entityController.getFuel()`
* (integer) `entityController.getRange()`
* (boolean) `entityController.canTeleportMultidimensional()`