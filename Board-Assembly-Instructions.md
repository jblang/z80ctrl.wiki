Here are some tips on assembling the z80ctrl board for the RC2014.

# Ordering an RC2014

The z80ctrl board is designed as a plug-in module for the [RC2014](http://rc2014.co.uk/) retrocomputer kit.  It requires the following RC2014 components:

- [Backplane Pro](https://www.tindie.com/products/Semachthemonkey/backplane-pro-for-rc2014-z80-homebrew-computer/). The z80ctrl board is not compatible with other backplanes because they lack the necessary control lines.
- [Z80 CPU v2.1 board](https://www.tindie.com/products/Semachthemonkey/z80-cpu-v21-for-enhanced-bus-rc2014/).
- [64K RAM board](https://www.tindie.com/products/Semachthemonkey/64k-ram-module-for-rc2014-z80-homebrew-computer/). The jumpers should be configured for a RAM start address of 0000H.
- The clock, serial, rom, and CF boards are not required, but you may also want to order these if you also plan to run the RC2014 without the z80ctrl board.  A [complete kit](https://www.tindie.com/products/Semachthemonkey/rc2014-pro-homebrew-z80-computer-kit/) is available.

# Obtaining Parts
- [Kits](https://www.tindie.com/products/mfkamprath/z80ctrl-card-kit-for-rc2014/) are available on Tindie. These include the PCB and all necessary components.
- [Gerbers](https://cdn.hackaday.io/files/1583386774332992/z80ctrl_rev4_gerber.zip) are available on Hackaday. I highly recommend [JLCPCB](https://jlcpcb.com/) for PCB fabrication.
- You can also order PCBs directly on [OSH Park](https://oshpark.com/shared_projects/J9AJJfLd) if you prefer. 
- A [bill of materials](https://github.com/jblang/z80ctrl/blob/master/hardware/z80ctrl_bom_REV4.csv) CSV is available in the repo.  Note that these part numbers are furnished as a convenience and other parts with similar values will usually work.
- The CSV can be uploaded to [Digi-Key](https://www.digikey.com/) or [Mouser](https://www.mouser.com/) to add the items directly to your cart. 
- The Pololu [SD Breakout](https://www.pololu.com/product/2587) is preferred, but not as many distributors carry it. REV3 and later also support the [Adafruit SD Breakout](https://www.adafruit.com/product/254), which is available from [Mouser](https://www.mouser.com/ProductDetail/Adafruit/254?qs=sGAEpiMZZMsMyYRRhGMFNu9gxkKdu10TYKPWLeYCwDQ%3d) and [Digi-Key](https://www.digikey.com/product-detail/en/adafruit-industries-llc/254/1528-1462-ND/5761230). However, Adafruit breakouts don't fit as nicely and they lack the ability to reset the SD card.
- [Tayda Electronics](https://www.taydaelectronics.com/) is a cheap source for commodity components (resistors, capacitors, header pins, etc.), but they do not carry the chips used by the z80ctrl.  Tayda part numbers are also listed in the BOM where applicable.
- For headers, I recommend buying 40-pin header and breaking it apart as needed. This is less expensive than buying individual pieces with the correct amount of pins for each connector.

# Assembly Tips

- Refer to the photo below:

![Board Image](https://raw.githubusercontent.com/jblang/z80ctrl/master/board.jpg)
- Refer to the [bill of materials](https://github.com/jblang/z80ctrl/blob/master/hardware/z80ctrl_bom_REV4.csv) and the [schematic](https://github.com/jblang/z80ctrl/blob/master/hardware/z80ctrl.pdf) to match parts to their labels on the PCB.
- Check the [hardware issues](https://github.com/jblang/z80ctrl/wiki/Known-Issues) page for a list of known problems and their fixes.
- If you run into trouble, search for z80ctrl on the [RC2014 Google Group](https://groups.google.com/forum/#!forum/rc2014-z80), and if you don't find a solution to your problem, feel free to ask.
- Note that U3 has changed from a 74HCT74 (dual flip-flop) in REV3 and earlier to a 74HCT02 (quad NOR gate) in REV4 and later.
- For LED D2, the cathode (short leg) should go into the square pad.
- If you do not wish to export serial signals from the AVR onto the RC2014 bus (for example, if you intend to use an external serial board),  you have three options:
  - Isolate the signals on the bus
  - Omit the pins from the bus header (RX1/TX1 are the fourth and fifth pins from the right on the bottom bus header; RX2/TX2 are the fourth and fifth from the right on the top header).
  - Cut the traces leading to these pins on the z80ctrl board.
- If you do not wish to export SPI signals from the AVR onto the RC2014 bus, omit the pins or cut the traces leading to the six pins on the rightmost three columns on the bus header. These bus lines are normally unused in a stock RC2014, but may be used by other third party cards.  If you chose not to export these signals, you will not be able to use the I/O expander board.
# Jumper configuration

- J9 (CLK/WAIT) jumper should be shorted in the CLK (left) position. The WAIT (right) position is intended to allow the z80ctrl to work with an external clock source but software support for this has not been written yet.
- J4 (IO WAIT ADDR) jumper should be shorted in the far right position (all addresses).  Other settings may not work correctly (see [known issues](https://github.com/jblang/z80ctrl/wiki/Known-Issues)).  If you get stuck in an endless loop when you boot CP/M, double-check this jumper.
- JP1 (VCC) can be shorted to provide power from your USB-to-serial adapter for initial programming and testing of the board. It should not be used to power the entire RC2014. The jumper should be removed before the z80ctrl card is inserted in the backplane.
- JP2 can be shorted to export the reset signal to the D15 line on the RC2014 bus so that any I/O expanders will be reset at the same time as the AVR. This line is normally unused in the RC2014, so it is usually safe to repurpose.
- J3 is an ISP header for programming the AVR. It should not have any jumper blocks on it.

Note: on REV3/REV4 the silkscreen on the back of the board incorrectly identifies JP2 as VCC from SERIAL2.

# Installing a Bootloader

- AVRs provided in the kits come with the bootloader already installed.
- If you source your own AVR, I highly recommend programming it with the [MightyCore](https://github.com/MCUdude/MightyCore) bootloader so that z80ctrl can be updated over the serial port.
- The easiest way to flash the bootloader is using a stand-alone [AVR programmer](https://www.pololu.com/product/3172) and the [Arduino IDE](https://www.arduino.cc/). Follow the MightyCore [instructions](https://github.com/MCUdude/MightyCore#how-to-install). Make sure you select the following options in the tools menu:
  - Board: "ATmega1284"
  - Pinout: "Standard"
  - Clock: "20 MHz external"
  - Compiler LTO: "Disabled (default)"
  - Variant: "1284P"
  - BOD: "2.7v"
  - Port: (the correct port for your ISP)
  - Programmer: (the type of ISP you are using)
- If you flash the bootloader some other way:
  - Use the [optiboot_flash_atmega1284p_UART0_115200_20000000L_B0_BIGBOOT.hex](https://raw.githubusercontent.com/MCUdude/MightyCore/master/avr/bootloaders/optiboot_flash/bootloaders/atmega1284p/20000000L/optiboot_flash_atmega1284p_UART0_115200_20000000L_B0_BIGBOOT.hex) bootloader image
  - Set your fuses to 0xf7 (low), 0xd6 (high), 0xfd (extended). 
  - For programmers that specify fuse bits individually, fuses named CKSEL3, SPIEN, EESAVE, BOOTRST, and BODLEVEL1 bits should be programmed. All others should be unprogrammed.

# Obtaining the AVR Toolchain

You will need to obtain the command-line AVR toolchain to build the firmware:

- **Windows**: Download the [AVR toolchain](http://blog.zakkemble.net/avr-gcc-builds/) for Windows.  This includes all necessary tools. Do *not* use WinAVR; it has not been updated since 2010 and will not build z80ctrl correctly.
- **Linux** (or [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)): Install gcc-avr, avr-libc, avrdude, and make packages from your package manager.
- **Mac OS X**: Use the [homebrew-avr](https://github.com/osx-cross/homebrew-avr) formulae to install via [Homebrew](https://brew.sh/).  Also install the avrdude package.

# Building z80ctrl Firmware

- Clone the repo using `git clone https://github.com/jblang/z80ctrl/` or download a zip of [master](https://github.com/jblang/z80ctrl/archive/master.zip).
- You will need to edit the `Makefile` to uncomment and change the configuration options:
  - At a minimum, you must set `BOARD_REV` to match your hardware revision.  Only REV3 and REV4 is supported by the latest firmware.
  - Set the `PORT` variable to match the serial port that your USB-to-Serial adapter uses. On Windows this will be `COMn`; on Linux, it will be `/dev/ttySn`; On Mac, it will be something like `/dev/cu.usbserial` or similar. Be aware that the COM port may change if you plug the adapter into a different USB port. 
  - If you want RAM paging support, set `PAGE_BASE` to the base address of your [RAM/ROM board](https://rc2014.co.uk/modules/512k-rom-512k-ram-module/)'s paging register.  This requires REV3 or later hardware.
  - If you want support for writing SST flash ROMs, uncomment `SST_FLASH=1`. This requires paging support and REV3 or later hardware.
  - If you want support for the TMS9918A chip, set `TMS_BASE` to the base address of your chip.  This requires z80ctrl REV3 or later and a [TMS9918A](https://github.com/jblang/TMS9918A) board.
  - Additional configuration options may have been added since this was written. Read the comments in the Makefile.
- Connect the SERIAL1 header to a USB serial adapter, making sure that the GND wire is **on top**.  Run `make install` in the repo directory.  If you change any options in the Makefile after building z80ctrl, you must run `make clean` first to guarantee that the changes take effect.
- If all goes well, your z80ctrl board should now be functional. Connect a terminal to the correct serial port at 115200, and you should be greeted with a `z80ctrl>` prompt.

# Getting Started

- Format an SD card as FAT32. Copy the [hello.hex](https://raw.githubusercontent.com/jblang/z80ctrl/master/examples/hello.hex) file to it.  Put the card in your z80ctrl board and reset it.  Type `dir` to confirm that it can read the card.  If so, run `loadhex hello.hex` and then `run 100`.  If everything is working correctly, `hello, world` will be printed out.
- To run CP/M programs directly from the SD card, you also need to copy the BDOS stub file called [bdos.bin](https://github.com/jblang/z80ctrl/blob/master/examples/bdos.bin) to the root directory of your SD card. With this file in place, CP/M .COM files can be executed just by typing their name and can access files directly from the FAT32 filesystem.
- Refer to the [user's guide](https://github.com/jblang/z80ctrl/wiki/Monitor-User-Guide) for an in-depth tutorial on the z80ctrl monitor interface.

# Compatible Software
- z80ctrl is compatible with disk images from Peter Schorn's [AltairZ80 emulator](https://schorn.ch/altair_4.php). To start with, I recommend downloading [CP/M 2.2](https://schorn.ch/cpm/zip/cpm2.zip) from Peter Schorn's [website](https://schorn.ch/altair_4.php).  Copy cpm2.dsk to your SD card and run `boot cpm2.dsk` to boot it. You should get an `A>`.  
- CP/M 2.2 disk images from the [Altair Clone](https://altairclone.com/downloads/cpm/CPM%202.2/) project will also work, but there's not much there that isn't already available from AltairZ80.
- The [Humongous CP/M Archive](http://www.classiccmp.org/cpmarchives/) has a massive collection of CP/M software including public domain software from the [Walnut Creek CP/M CD-ROM](http://www.classiccmp.org/cpmarchives/ftp.php?b=cpm/Software/WalnutCD). 
- Commercial CP/M software is available on the [Retrocomputing Archive](http://www.retroarchive.org/). 
- Now download more software and have fun!