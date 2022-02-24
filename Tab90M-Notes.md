## Tab90m Notes
My device is the ISO-DE version of the Tab90m. This seems to be noted in the PCB marking.

### General
- Holtek HT50F52352, seems to be a differently labeled version of the [HT32F52352](https://www.holtek.com/productdetail/-/vg/HT32F52342-52)
    - ARM Cortex M0+
    - 128KB Flash
    - 16KB SRAM
    - 64-pin LQFP package
- [MX25R4035](http://www.icshopic.com/Macronix/mx25r4035fm1il0.html)
    - 4Mbit SPI Flash
- 3x MBIA043 LED Driver
- HCT138 demultiplexer

### PCB
Marking: 

| VT2090MBR |     |     |     | VT2090MN |     |     |     |
|-----------|-----|-----|-----|----------|-----|-----|-----|
| EU2       | EU1 | US2 | US1 | EU2      | EU1 | US2 | US1 |
|           |     |     |     |          | x   |     |     |


KA01E56122H010-AH0820 V05

CYKB265 v5.0.0 20180820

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

#### Additional Notes
Tab90m main PCB is shared with the Tab90 [proof](https://youtu.be/9NujWEl5gH0?t=542) but the latter has an additional PCB for Bluetooth and battery management.
It has pads for per switch RGB LEDs. It is likely possible to add them as it adding them works on the Vortex Vibe.
[XZMDKCBDDG45S-9](https://store.nacsemi.com/Products/Detail?part=XZMDKCBDDG45S-9&stock=SUNL00000000018&Mfr=SUNLED) would fit.
