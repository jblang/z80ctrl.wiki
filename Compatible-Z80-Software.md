z80ctrl is able to run many unmodified 8080 and Z80 programs and disk images from the following sources:

- [SIMH AltairZ80](https://schorn.ch/altair.html) emulator project.
- [Altair Clone](http://altairclone.com) project's [download](http://altairclone.com/downloads/) site.
- For cross-assembling your own programs, I suggest using [Sjasm](https://github.com/Konamiman/Sjasm) for Zilog mnemonics, or [asm8080](http://asm8080.sourceforge.net/) for Intel mnemonics. 
- After assembling the programs, a hex file can be generated using the objcopy tool from GNU binutils:  `objcopy -I binary -O ihex  --change-addresses <start address> <input file> <output file>`
- Note that Altair Basic will not run on the Z80. This is due to subtle incompatibilities between the 8080 and Z80 status registers and is not anything specific to my project.