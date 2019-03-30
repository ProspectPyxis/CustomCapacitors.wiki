A capacitor, when first placed, will have one input side (marked by a dark cyan dot) and one output side (marked by a dark red dot) opposite to each other, with the input side facing you if you were sneaking and the output side otherwise. If the Simple Wrench from Pyxis Lib is enabled, you can use it to configure the capacitor sides by right clicking each face to cycle between no IO, input side, and output side. If you sneak while using the wrench, you will configure the side opposite to what you're using the wrench on instead.

All capacitors are stored in .json files, which are placed in `customcapacitors/capacitors` in the config folder. The file can be named anything.
You can see the format for capacitors [here](https://github.com/ProspectPyxis/CustomCapacitors/wiki/Capacitor-File-Format), and you can also look at some capacitor examples [here](https://github.com/ProspectPyxis/CustomCapacitors/wiki/Example-Files).

To make a recipe for a capacitor, you can first get it from creative mode, then use the command `/ct hand` while holding the capacitor. Then, use the resulting string as the output for a recipe.

**Note on capacitor editing:** If you've edited a capacitor while it exists in any world, please _either make a backup of your world_ or _remove all capacitors of the type being edited_ to ensure that nothing breaks!