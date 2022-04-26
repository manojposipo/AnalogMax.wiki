## Overview

The Trenz Electronic TEI0010 AnalogMax is a low cost small-sized FPGA module integrating an Intel® MAX® 10 FPGA SoC, 8 MByte serial memory for configuration and operation and 8 MByte SDRAM. The board is equipped with several sensors for analog values like a 3-axis accelerometer, temperature sensor, smoke detector and a 8-channel 12bit ADC/DAC.

Refer to [http://trenz.org/analogmax-info]() for the current online version of this manual and other available documentation.

### Key Features

- Intel® MAX® 10 10M08 FPGA SoC
- 8 MByte SDRAM
- 8 MByte QSPI Flash memory
- Onboard oscillator with 3 selectable frequencies
- Analog Devices ADXL362 MEMS 3-axis accelerometer
- Analog Devices ADT7320 temperature sensor
- Analog Devices ADPD188BI smoke detector
- Analog Devices AD5592R ADC/DAC
- JTAG and UART over Micro USB2 connector
- 1x6 pin header for JTAG access to FPGA SoC
- 1x PMOD header providing 8 I/O
- 2x 14-pin headers (2,54 mm pitch) providing I/O with 7 analog inputs as alternative function
- 1x 3-pin header providing 2 analog inputs or 1 digital I/O
- 8x user LEDs
- 1x user push button
- 5.0V single power supply with on-board voltage regulators
- Size: 61.5 x 25 mm

## Block Diagram

![](https://github.com/ArrowElectronics/AnalogMAX/raw/master/images/TEI0010_TRM_BD.png)

## Main Components

![](https://github.com/ArrowElectronics/AnalogMAX/raw/master/images/TEI0010_TRM_main_components.png)

1. Intel® MAX® 10 10M08 FPGA SoC, U1
1. 8 Mbyte SDRAM 166MHz, U2
1. LT LTC1799 oscillator, U10
1. Analog Devices ADXL362BCCZ MEMS 3-axis accelerometer, U11 Analog Devices ADT7320UCPZ temperature sensor, U8
1. Analog Devices ADPD188BI smoke detector, U14
1. Winbond W74M64FV QSPI Flash memory, U5
1. Analog Devices AD5592RBCPZ ADC/DAC, U12
1. 12.0000 MHz MEMS oscillator, U7
1. FTDI USB2 to JTAG/UART adapter, U3
1. Push button (reset), S1
1. Micro USB2 B socket (receptacle), J9
1. Configuration EEPROM for FTDI chip, U9
1. Push button (user), S2
1. 8x red user LEDs, D2 ... D9
1. Red LED (Conf. DONE), D10
1. Green LED (indicating 3.3V supply voltage), D1
1. 3-pin header (2.54mm pitch), J3
1. 1x14 pin header (2.54mm pitch), J1
1. 1x6 pin header (2.54mm pitch), J4
1. 1x14 pin header (2.54mm pitch), J2
1. 2x6 Pmod connector, J6

### Initial Delivery State

| Storage device name | Content | Notes |
| --- | --- | --- |
| Quad SPI Flash, U5 | Empty | - |
| FTDI chip configuration EEPROM, U9 | Programmed | Arrow Blaster identification |

#### Table: Initial delivery state of programmable devices on the module

