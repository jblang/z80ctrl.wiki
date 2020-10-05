This board is intended for use with the z80ctrl board and consolidates a Z80 CPU, 512KB of bankable RAM, and RTC in a single slot.  This board is not usable without the z80ctrl board to initialize the RAM and serve as a bridge from the Z80 to the RTC.

![](https://raw.githubusercontent.com/jblang/z80ctrl/master/z80ram/board.jpg)

## Z80 CPU

This board is intended to use the Zilog Z84C0010PEG 10MHz Z80 CPU. Other pin-compatible Z80 chips may work, but the z80ctrl can generate a clock signal up to 10MHz, so the CPU should be able to handle this. The CPU is connected to the RAM and RC2014 bus. There are pullup resistors for the NMI, WAIT, BUSRQ, and INT lines to prevent false triggering.  The RESET line is expected to be pulled up on the backplane. The CPU is not directly connected to the RTC chip, so the z80ctrl board is required to access it.

## 512KB RAM

The 512KB RAM is divided into 16 32KB banks, any of which can be mapped into the upper and lower halves of the Z80's 64KB address space.  The two 4-bit bank addresses are stored in an 8-bit register accessible at I/O addresses 70-7FH (D0-DFH on the REV1 board due to a wiring error). All 16 addresses are mirrors of the same register.  The bank register is write-only so software must independently keep track of the current bank addresses. The lower nybble specifies the bank for the lower 32K and the upper nybble specifies the bank for the upper 32K. Therefore a value of 10H maps the first 64K of physical RAM to the Z80's 64K address space. The bank register is not initialized on power up so random banks will be selected until the z80ctrl initializes it.

## DS1302+ Three-Wire RTC

The [DS1302+](https://datasheets.maximintegrated.com/en/ds/DS1302.pdf) RTC chip is connected to the SPI signals that the z80ctrl exposes on the user lines of the RC2014 bus.  The SCK, MISO, and AUXCS1 lines from the z80ctrl board are used.  The MISO line handles both inbound and outbound traffic since the RTC uses a three-wire protocol instead of true SPI.  When the z80ctrl wants to access the RTC, it disables SPI, asserts the AUXCS1 line, and bit-bangs the three-wire protocol using the SCK and MISO lines.  The z80ctrl exposes the RTC to the Z80 on I/O ports 00-02H.  A value of 0 should be written to port 0 to select the RTC (other values may be used to select different SPI peripherals on other boards).  Port 1 should be set to the address of the desired RTC register from the datasheet. The selected value can then be read or written on port 2.

## Bill of Materials

| Reference | Part |
|-|-|
| J1/J2 | 2x40 right angle pin header with extra pins removed |
| U1 | Z84C0010PEG Z80 CPU |
| U2 | 74HCT574 octal D-type flip-flop |
| U3 | 74HCT257 quad 2-input multiplexer | 
| U4 | AS6C4008-55PCN 512K SRAM |
| U5 | DS1302+ serial real-time clock |
| Y1 | 32 kHz crystal (Citizen CFS-20632768DZBB or similar) |
| Q1 | 2N7000 or similar N-channel enhancement mode MOSFET |
| BT1 | 12mm battery holder (Keystone 3001 or similar) |
| RN1 | 4x 10K resistor network (Bourns 4605X-AP1-103LF or similar) |
| R1 | 10K 1/4 watt resistor |
| C1-C6 | 0.1uf ceramic capacitor |

**Important**: Make a solder bump on the GND pad of the battery holder **before** you solder BT1 in place. The battery won't make good contact with the pad otherwise, and it will be hard to add after the fact.

The RTC (U5) may be omitted if not desired.  If the RTC is omitted, BT1, Y1, R1, and Q1 can also be omitted.  