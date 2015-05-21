How to add a block from another mod as a peripheral
=====================================

This tutorial assumes that you have
* A MinecraftForge workspace
* The computercraft API
* This API

========================================

**This Example will use IC2 as an example!**

First, you want a PeripheralProvider class. Put the `@PeripheralTarget` annotation.

Example: `@PeripheralTarget(name = "IC2_energystorage", targetClass = ic2.api.energy.tile.IEnergyStorage.class)`


Add whatever methods you want.

Example:
`@LuaMethod(name = "getEnergyStored")`

`public double getEnergyStored(TileEntity tile) {`

`  return (double((IEnergyStroage) tile).getStored())`

`}`