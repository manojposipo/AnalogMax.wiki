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

### Main Components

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

### Control Signals

To get started with TEI0010 board, some basic signals are essential and are described in the following table:

| Control Signal | Switch / Button / LED / Pin | Signal Schematic Names | Connected to | Functionality | Notes |
| --- | --- | --- | --- | --- | --- |
| MAX10 FPGA U1 JTAGEN | header J4, pin 2 | JTAGEN | MAX10 FPGA U1, bank 1B, pin E5 | high or floating: MAX 10 JTAG enabled,low: MAX 10 JTAG disabled | switch the JTAG pins to user I/O if pin is driven low |
| MAX10 FPGA U1 Reset |	header J2, pin 10 | RESET | MAX10 FPGA U1, bank 8, pin E7 | low active reset line | also connected to Reset push button S1 |
| Supply voltage indicator | Green LED D1 | 3.3V | DC-DC converter U4 | indicating 3.3V voltage level | - |
| Configuration DONE indicator | Red LED D10 | CONF_DONE | MAX10 FPGA U1, bank 8, pin C5 | indicating FPGA configuration completed | OFF: configuration completed, ON: FPGA not configured |
| Reset Push button | S1 | RESET | MAX10 FPGA U1, bank 8, pin E7 | low active logic | - |
| User Push button | S2	| USER_BTN | MAX10 FPGA U1, bank 8, pin E6 | low active logic | available to user |

#### Table control

### Boot Process

The FPGA configuration for Intel® MAX® 10 FPGAs can be stored through JTAG interface (using a POF file) on the FPGA itself since the Intel® MAX® 10 FPGA offers non-volatile memory on chip. The FPGA configuration is loaded from the MAX10 non-volatile CFM memory when the board is powered up.

To configure the FPGA directly, the JTAG interface can be used to configure the FPGA SRAM (using a SOF file), then the configuration is lost after power off.

## Signals, Interfaces and Pins

### I/Os on Pin Headers and Connectors

I/O signals of the FPGA SoC's I/O banks connected to the board's pin headers and connectors:

<table>
<tr>
<th>Bank</th>
<th>Connector Designator</th>
<th>I/O Signal Count</th>
<th>Bank Voltage</th>
<th>Notes</th>
</tr>
<tr>
<td rowspan=2>2</td>
<td>J1</td>
<td>4 I/O's</td>
<td rowspan=2>3.3V</td>
<td>-</td>
</tr>
<tr>
<td>J6</td>
<td>8 I/O's</td>
<td>Pmod connector</td>
</tr>
<tr>
<td rowspan=2>5</td>
<td>J1</td>
<td>2 I/O's</td>
<td rowspan=2>3.3V</td>
<td>-</td>
</tr>
<tr>
<td>J2</td>
<td>9 I/O's</td>
<td>2 I/O's of bank 5 can be pulled-up to 3.3V (4K7 resistors)</td>
</tr>
<tr>
<td rowspan=2>1B</td>
<td>J4</td>
<td>JTAG interface and 'JTAGEN' signal (5 I/O's)</td>
<td rowspan=2>3.3V</td>
<td>JTAG enable signal (JTAGEN) on pin J4-2, switch between user I/O pins and JTAG pin functions</td>
</tr>
<tr>
<td>J3</td>
<td>1 I/O's</td>
<td>-</td>
</tr>
</table>


#### Table: General overview of single ended I/O's on board headers

### JTAG Interface

Primary JTAG access to the FPGA SoC device U1 is provided through Micro USB2 B connector J9. The JTAG interface is created by the FTDI FT2232H USB2 to JTAG/UART adapter IC U3.

Optionally 1x6 male pin header J4 can be fitted on board for access to the JTAG interface between FTDI and FPGA on board. The pin assignment of header J4 is shown on table below:

| JTAG Signal | Pin on Header J4 | Note |
| --- | --- | --- |
| TMSTCK | 3 | - |
| TDI | 5 | - |
| TDO | 4 | - |
| TMS | 6 | - | 
| JTAGEN | 2 | leave open for normal operation |


#### Table: Optional JTAG pin header

### Micro-USB2 Connector

The Micro-USB2 connector J9 provides an interface to access the UART and JTAG functions via FTDI FT2232 chip. The use of this feature requires that USB driver is installed on your host PC.

### FPGA I/O banks

Table below contains the signals and interfaces of the FPGA banks connected to pins and peripherals of the board:

