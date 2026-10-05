The Didj-Fi (pronounced digi-fi) is a set of cartridges with WiFi for Leapfrog devices. The design is open hardware and open source. You can find [[https://github.com/jkent/Didj-Fi|the source repository here]].

## Didj-Fi USB

<img src="https://github.com/jkent/Didj-Fi/blob/master/Didj-Fi USB/doc/pcb_front.png" align="right" alt="Didj-Fi USB PCB Front">

  * ESP-12F module
  * CH340E USB UART
  * USB Micro B connector
  * 3-position switch for boot mode

Boot mode switch:

|Direction        |mode          |
|-----------------|--------------|
|Counter-clockwise|UART          |
|Center           |Device default|
|Clockwise        |None (RAM)    |

**Note**: For the Leapster Explorer and LeapPad Explorer 1 you must [[make some modifications]] to the device for UART boot to work.
<br clear="right">

## Didj-Fi NAND

<img src="https://github.com/jkent/Didj-Fi/blob/master/Didj-Fi NAND/doc/pcb_front.png" align="right" alt="Didj-Fi NAND PCB Front">

  * ESP-12F module
  * Large block NAND
  * 4-pin serial header
  * Solder jumpers for boot mode

**Note**: The v1.0 silkscreen table is backwards in regards to the Cartridge and Internal NAND boot options. Please use the below table.

Boot mode solder jumpers:

|SD[7]|SD[6]|SD[5]|Boot mode     |
|-----|-----|-----|--------------|
|  X  |  X  |  X  |Device default|
|  X  |  0  |  0  |UART          |
|  0  |  0  |  1  |Cartridge NAND|
|  1  |  0  |  1  |Internal NAND |
|  X  |  1  |  1  |None (RAM)    |

**Note**: For the Leapster Explorer and LeapPad Explorer 1 you must [[make some modifications]] to the device for UART and NAND boot modes to work.
<br clear="right">