## pok3rtool
The `pok3rtool` CLI application runs on Linux, Windows, and Mac OS X. Along with some development tools, `pok3rtool` implements the firmware update protocol over USB for the POK3R and POK3R RGB.

The `pok3rtool` executable is built with CMake. You will need the LibChaos submodule cloned to build it. After it is compiled, it should have no runtime dependencies, and can be run portably.

**WARNING: THIS TOOL IS RELATIVELY UNTESTED, AND HAS A VERY REAL RISK OF CORRUPTING YOUR KEYBOARD, MAKING IT UNUSABLE WITHOUT EXPENSIVE DEVELOPMENT TOOLS. PROCEED AT YOUR OWN RISK.**

### Commands
`version`  
Read the version from the keyboard.

`setversion <version>`  
Write the version to the keyboard. The version can be any string value, within a reasonable length.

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

### Global Flags
`--ok`  
Suppress warning message.

`--pok3r`  
Force connecting to POK3R.

`--pok3r-rgb`  
Force connecting to POK3R RGB.

### Examples
`./pok3rtool version --ok`  
Read the version from any device.

`./pok3rtool bootloader --ok --pok3r`  
Reset to the bootloader firmware on a POK3R.

`./pok3rtool flash --ok --pok3r-rgb V130 disassemble/pok3r_rgb/v130/firmware_v130.bin`  
Upload firmware to a POK3R RGB, set the version "V130".