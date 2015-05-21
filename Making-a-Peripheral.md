How to make a peripheral
======================================

This tutorial assumes that you have
* A MinecraftForge workspace
* The computercraft API
* This API

========================================



First, you want a `Block` class. Make it a regular block class. Do not implement `IPeripheralProvider` here.

Next you will also want a `TileEntity` class. Do not implement `IPeripheral` here!

You also want a PeripheralProvider class. Remember to add the `@PeripheralTarget` annotation.

Example: `@PeripheralTarget(getPeripheralName = "myMod_DEMO_Peripheral", targetClass = TileEntityDemoPeripheral.class)`

targetClass must be a TileEntity!

In your `init` method, You want to add
`boolean success = FMLInterModComms.sendMessage("ComputerCraftFramework", "addPeripheralTarget", "fully.Qualified.Path.To.Class");`. Replace "fully.Qualified.Path.To.Class" with the full path to `PeripheralProvider`.

Now, to add Lua methods, add a method as follows:

`@LuaMethod(name = "sayText", description = "Says something to chat.")`

`public void saySomething(TileEntity tile, String say, double range) {`

`  MyModClass.NETWORK.sendPacket(new APacket(/** SOMETHING */));`

`}`

__WARNING! Make sure you method takes a TileEntity as the first parameter. The field name is the method name in lua, so enter `sayText` instead of `saySomething`__

The API will detect this method and add it to the peripheral. 

====================================
Back in computercraft, enter `lua` then

`test = peripheral.find("myMod_DEMO_Peripheral")`

`test.sayText("Hello World!", 10)`

`test.sayText("Hello World!")`.

Your result will be:
`**"<Something> Hello World!"**`
IN THE CONSOLE: `Bad argument #1, expected int, got nil.`

Yep, the API will help you check for missing parameters.

Note: the chat output will be different based on your packet code.

All that is left is to register the Block and TileEntity!