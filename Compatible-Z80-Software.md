z80ctrl is able to run many unmodified 8080 and Z80 programs and disk images from the following sources:

- [Altair Clone](http://altairclone.com) project's [download](http://altairclone.com/downloads/) site.  The disk images here should be booted using the standard Altair Disk Bootloader via the `dboot` monitor command.
- [SIMH AltairZ80](https://schorn.ch/altair.html) emulator project. These disk images should be booted using the SIMH bootloader via the `sboot` monitor command.
- [Z80pack](http://www.autometer.de/unix4fun/z80pack/) hex files and disk images for the Altair 8800 and IMSAI 8080.
- For cross-assembling your own programs, I suggest using [z80asm](http://www.nongnu.org/z80asm/) for Zilog mnemonics, or [asm8080](http://asm8080.sourceforge.net/) for Intel mnemonics. After assembling the programs, a hex file can be generated using the `objcopy` command from GNU binutils.  
- If you don't have an SD card, you can embed Z80 software directly in the AVR memory using `xxd -i` to generate C header files with an array containing the machine code.  This was used for the built-in `altmon`, `sboot`, and `dboot` monitor commands.
- Note that Altair Basic will not run on the Z80. This is due to subtle incompatibilites between the 8080 and Z80 status registers and is not anything specific to my project.