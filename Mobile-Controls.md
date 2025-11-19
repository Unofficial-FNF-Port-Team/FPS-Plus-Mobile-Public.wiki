**Welcome to the FPS Plus Mobile wiki!**

Here you will learn how to use the mobile controls

It's the same thing as in Codename Engine

Before you begin, remember to import

`import mobile.flixel.FlxDPadMode;`

`import mobile.flixel.FlxActionMode;`

***

### addVirtualPad(DPad, Action)
* This allows you to add the virtual buttons
Example: `addVirtualPad(FlxDPadMode.UP_DOWN, FlxActionMode.A_B);`

### addVirtualPadCamera()
* It just adds a camera to the Virtual Pad
(It automatically adds the Virtual Pad to this camera)

### removeVirtualPad()
* It simply removes the Virtual Pad

### addMobileControls(DefaultDrawTarget)
* Adds PlayState Control (Hitbox)
* I recommend using it only like this: `addMobileControls(false);`

### removeMobileControls()
* The name says it all, lol