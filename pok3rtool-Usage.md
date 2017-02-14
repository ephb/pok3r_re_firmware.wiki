## pok3rtool
The `pok3rtool` CLI application runs on Linux, Windows, and Mac OS X. Along with some development tools, `pok3rtool` implements the firmware update protocol over USB for the POK3R and POK3R RGB.

The `pok3rtool` executable is built with CMake. You will need the LibChaos submodule cloned to build it. After it is compiled, it should have no runtime dependencies, and can be run portably.

**WARNING: THIS TOOL IS RELATIVELY UNTESTED, AND HAS A VERY REAL RISK OF CORRUPTING YOUR KEYBOARD, MAKING IT UNUSABLE WITHOUT EXPENSIVE DEVELOPMENT TOOLS. PROCEED AT YOUR OWN RISK.**

### Commands
`version`  
Read the version from the keyboard.

`setversion <version>`  
Write the version to the keyboard.

`info`  
Read miscellaneous information from the keyboard. For development.

`reboot`  
Reset the keyboard to the main firmware.

`bootloader`  
Reset the keyboard to the bootloader firmware.

`dump <output>`  
On patched firmware, read the contents of flash out of the keyboard. For development.

`flash <version> <firmware>`  
Write new firmware and version to the keyboard.

### Flags
`--ok`  
Suppress warning message.

`--pok3r`  
Force connecting to POK3R.

`--pok3r-rgb`  
Force connecting to POK3R RGB.