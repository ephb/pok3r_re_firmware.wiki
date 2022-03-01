## Tab75 Notes

### General
- Holtek HT50F52352, seems to be a differently labeled version of the HT32F52352
    - ARM Cortex M0+
    - 128KB Flash
    - 16KB SRAM
    - 64-pin LQFP package
- GD25Q40
    - 4Mbit SPI Flash
- MBIA043 LED Driver


### PCB
Marking: 

KA01E63122H010-AH0820 V05
CYKB259 v5.0.0 20180820

#### Header CN2
This is a 100mil SWD debug header. To use a debugger, you will likely need to make a custom adapter cable, and solder something to this header.
- Pin 1: 3.3V
- Pin 2: SWDIO
- Pin 3: SWCLK
- Pin 4: nRST
- Pin 5: GND

#### Header SEL2
- Pin 1: BOOT1 (unconfirmed)
- Pin 2: GND