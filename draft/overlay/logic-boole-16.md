<!--
---
name: Logic Boole 16
class: board
type: instrument
formfactor: HAT
manufacturer: Near Field Supply
description: A 16-channel USB 3 logic analyzer
url: https://nearfieldsupply.com/boards/logic-boole-16/
github: https://github.com/mgwalkerjr95/logic-boole-16
schematic: https://github.com/mgwalkerjr95/logic-boole-16/blob/main/boards/v1.0.1/hardware/logic-boole-16_v1.0.1_schematic.pdf
buy: https://nearfieldsupply.com/boards/logic-boole-16/
image: 'logic-boole-16.png'
pincount: 40
eeprom: yes
power:
  '1':
  '2':
  '4':
  '17':
ground:
  '6':
  '9':
  '14':
  '20':
  '25':
  '30':
  '34':
  '39':
pin:
  '3':
    name: A0, JP2
    mode: input
  '5':
    name: A1, JP3
    mode: input
  '8':
    name: A2, JP9
    mode: input
  '10':
    name: A3, JP10
    mode: input
  '19':
    name: A4, JP7
    mode: input
  '21':
    name: A5, JP6
    mode: input
  '23':
    name: A6, JP8
    mode: input
  '24':
    name: A7, JP5
    mode: input
  '26':
    name: B0, JP4
    mode: input
-->
#Logic Boole 16

A 16-channel logic analyzer with a Spartan-6 FPGA and an Infineon FX3 USB 3 controller, for the Raspberry Pi 4 and 5. It takes 5V from the header and sends its samples through a USB cable to one of the Pi's USB 3 ports.

As shipped the board uses no GPIO, so a second HAT can go on top. The nine GPIO pins marked here connect only when their solder jumpers are closed. Each label gives the analyzer's channel and the jumper. The analyzer can then watch the Pi's own I2C, UART and SPI lines without any leads. With a jumper closed the board is no longer a stackable HAT+: move the ID EEPROM's address jumper (JP1) to 0x50 as well.

* 16 channels at 200 MS/s, 8 at 375 MS/s or 4 at 750 MS/s
* A threshold for each group of 8 channels, 0.3V to 6V
* HAT+ ID EEPROM at 0x51 on ID_SD and ID_SC
* 82 x 86mm, larger than a standard HAT
* The 40-pin stacking header is included but not soldered

Install the software on Raspberry Pi OS:

```bash
sudo apt install pipx
pipx ensurepath
pipx install logicboole
```

Open a new terminal, then check the board:

```bash
logicboole check
```

The KiCad project, FPGA design and software are open source.
