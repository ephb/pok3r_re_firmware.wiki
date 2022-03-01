## Vortex ViBE Notes

### General
- [Holtek HT32F1654](https://www.holtek.com/productdetail/-/vg/HT32F1653_1654)
    - ARM Cortex M3
    - 64KB Flash
    - 16KB SRAM
    - 64LQFP LQFP package
- GD25Q40 (?)
    - 4Mbit SPI Flash
- 3x MBIA043 LED Driver
- HCT138 demultiplexer


### PCB
Marking: 

VT2026R V02 0323AG
FR-4 TIN T=1.2mm
KA01

#### Header CN2
(unconfirmed)

This is a 100mil SWD debug header. To use a debugger, you will likely need to make a custom adapter cable, and solder something to this header.
- Pin 1: 3.3V
- Pin 2: SWDIO
- Pin 3: SWCLK
- Pin 4: nRST
- Pin 5: GND

#### Header SEL2
(unconfirmed)

- Pin 1: BOOT1
- Pin 2: GND