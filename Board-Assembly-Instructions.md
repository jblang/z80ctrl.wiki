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
- The [SD Breakout](https://www.pololu.com/product/2587) board used on REV1 and REV2 must be ordered directly from Pololu. 
 REV3 still supports the Pololu breakout but also includes a header for the [Adafruit SD Breakout](https://www.adafruit.com/product/254), which is also available from [Mouser](https://www.mouser.com/ProductDetail/Adafruit/254?qs=sGAEpiMZZMsMyYRRhGMFNu9gxkKdu10TYKPWLeYCwDQ%3d) and [Digi-Key](https://www.digikey.com/product-detail/en/adafruit-industries-llc/254/1528-1462-ND/5761230).
- [Tayda Electronics](https://www.taydaelectronics.com/) is a cheap source for commodity components (resistors, capacitors, header pins, etc.), but they do not carry the chips used by the RC2014.  Tayda part numbers are also listed in the BOM.
- For headers, I recommend buying 40-pin header and breaking it apart as needed. This is less expensive than buying individual pieces with the correct amount of pins for each connector.

# Assembly Tips

- Refer to the [bill of materials](https://github.com/jblang/z80ctrl/blob/master/hardware/z80ctrl_bom_REV4.csv) and the [schematic](https://github.com/jblang/z80ctrl/blob/master/hardware/z80ctrl.pdf) to match parts to their labels on the PCB.
- Check the [hardware issues](https://github.com/jblang/z80ctrl/wiki/Known-Issues) page for a list of known problems and their fixes.
- Read through the [z80ctrl board trials and tribulations](https://groups.google.com/forum/#!topic/rc2014-z80/yc8g_ugiseo) thread to see what problems others have encountered, and if you don't see an answer to your problem, feel free to ask.
- Watch this [YouTube video](https://www.youtube.com/watch?v=_iZxZO_yfaE) for a tour of the PCB.
- Refer to the photo below:

![Board Image](https://raw.githubusercontent.com/jblang/z80ctrl/master/board.jpg)

# Installing a Bootloader

- AVRs provided in the kits come with the bootloader already installed.
- I highly recommend using the [MightyCore](https://github.com/MCUdude/MightyCore) bootloader so that the AVR can be programmed over the serial port.
- Important! If you have the REV1 board, the AVR must be programmed with the bootloader before it is socketed into the board. REV2 board adds an ISP header.
- The easiest way to flash the bootloader is using a stand-alone [AVR programmer](https://www.pololu.com/product/3172) and the [Arduino IDE](https://www.arduino.cc/). 
- Follow the MightyCore [instructions](https://github.com/MCUdude/MightyCore#how-to-install). Make sure you select the following options in the tools menu:
  - Board: "ATmega1284"
  - Pinout: "Standard"
  - Clock: "20 MHz external"
  - Compiler LTO: "Disabled (default)"
  - Variant: "1284P"
  - BOD: "2.7v"
  - Port: (the correct port for your ISP)
  - Programmer: (the type of ISP you are using)
- If you program it some other way, make sure you use the [optiboot_flash_atmega1284p_UART0_115200_20000000L.hex](https://raw.githubusercontent.com/MCUdude/MightyCore/master/avr/bootloaders/optiboot_flash/atmega1284p/optiboot_flash_atmega1284p_UART0_115200_20000000L.hex) bootloader file, and that your fuses are set to 0xf7 (low), 0xd6 (high), 0xfd (extended). For programmers that specify fuse bits individually, fuses named CKSEL3, SPIEN, EESAVE, BOOTRST, and BODLEVEL1 bits should be programmed. All others should be unprogrammed.

# Obtaining the AVR Toolchain

You will need to obtain the command-line AVR toolchain to build the firmware:

- **Windows**: Download the [AVR toolchain](http://blog.zakkemble.net/avr-gcc-builds/) for Windows.  This includes all necessary tools. Do *not* use WinAVR; it has not been updated since 2010 and will not build z80ctrl correctly.
- **Linux** (or [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)): Install gcc-avr, avr-libc, avrdude, and make packages from your package manager.
- **Mac OS X**: Use the [homebrew-avr](https://github.com/osx-cross/homebrew-avr) formulae to install via [Homebrew](https://brew.sh/).  Also install the avrdude package.

# Building z80ctrl Firmware

- Clone the repo using `git clone https://github.com/jblang/z80ctrl/` or download a zip of [master](https://github.com/jblang/z80ctrl/archive/master.zip).
- You will need to edit the `Makefile` and uncomment and change the configuration options:
  - At a minimum, you must set `BOARD_REV` to match your hardware revision.  Only REV3 and REV4 is supported by the latest firmware.
  - Set the `PORT` variable to match the serial port that your USB-to-Serial adapter uses. Be aware that the COM port may change if you plug the adapter into a different USB port.  On Windows this will be `COMn`; on Linux, it will be `/dev/ttySn`; On Mac, it will be something like `/dev/cu.usbserial` or similar.
  - If you want RAM paging support, set `PAGE_BASE` to the base address of your [RAM/ROM board](https://rc2014.co.uk/modules/512k-rom-512k-ram-module/)'s paging register.  This requires REV3 hardware.
  - If you want support for writing SST flash ROMs, uncomment `SST_FLASH=1`. This requires paging support and REV3 hardware.
  - If you want support for the TMS9918A chip, set `TMS_BASE` to the base address of your chip.  This requires z80ctrl REV3 and a [rc9918](https://github.com/jblang/rc9918) board.
  - Additional configuration options may have been added since this was written. Read the comments in the Makefile.
- Connect the SERIAL1 header to a USB serial adapter, making sure that the GND wire is **on top**.  Run `make install` in the repo directory.
- If all goes well, your z80ctrl board should now be functional. Connect a terminal to the correct serial port at 115200, and you should be greeted with a `z80ctrl` prompt.
- If you have problems, double check your hardware. Are there cold joints or bridges? Are you running into something on the list of known issues?  Also, double-check that you have programmed the correct fuse bits (see above).

# Installing Software

- Format an SD card as FAT32. Copy the [hello.hex](https://raw.githubusercontent.com/jblang/z80ctrl/master/hello.hex) file to it.  Put the card in your z80ctrl board and reset it.  Type `dir` to confirm that it can read the card.  If so, run `loadhex hello.hex` and then `run 100`.  If everything is working correctly, `hello, world` will be printed out.
- Refer to the [user's guide](https://github.com/jblang/z80ctrl/wiki/Monitor-User-Guide) for an in-depth tutorial on the z80ctrl monitor interface.
- Look at the list of [Compatible Z80 Software](https://github.com/jblang/z80ctrl/wiki/Compatible-Z80-Software). To start with, I recommend downloading [CP/M 2.2](https://schorn.ch/cpm/zip/cpm2.zip) from Peter Schorn's [website](https://schorn.ch/altair_4.php).  Copy cpm2.dsk to your SD card and run `boot cpm2.dsk` to boot it. You should get an `A>`.
- Now download more software and have fun!