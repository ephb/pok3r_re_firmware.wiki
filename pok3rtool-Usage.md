## pok3rtool
The `pok3rtool` CLI application runs on Linux, Windows, and Mac OS X. Along with some development tools, `pok3rtool` implements the firmware update protocol over USB for the POK3R and POK3R RGB.

The `pok3rtool` executable is built with CMake. You will need the LibChaos submodule cloned to build it. After it is compiled, it should have no runtime dependencies, and can be run portably.

**WARNING: THIS TOOL IS RELATIVELY UNTESTED, AND HAS A VERY REAL RISK OF CORRUPTING YOUR KEYBOARD, MAKING IT UNUSABLE WITHOUT EXPENSIVE DEVELOPMENT TOOLS. PROCEED AT YOUR OWN RISK.**

### Commands

`version`

    Get the version from a POK3R, POK3R RGB, or CORE

`setversion <version>`

`info`
`reboot`
`bootloader`
`dump <output>`
`flash <version> <firmware>`

### Flags

    `--pok3r` Force connecting to POK3R
    `--pok3r-rgb` Force connecting to POK3R RGB