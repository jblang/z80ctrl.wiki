The AVR firmware contains a built-in monitor program to allow control of the Z80.  When the AVR starts up, it presents a `z80ctrl>` prompt. The following commands are provided:

- Dump, disassemble, or fill memory (`dump`, `disasm`, `fill`)
- List files on the SD card (`dir`)
- Load and save Intel HEX files (`loadhex`, `savehex`)
- Mount, unmount, and boot from disk images (`mount`, `unmount`, `sboot`, `dboot`)
- Set breakpoints and watchpoints, and debug a program (`break`, `watch`, `debug`, `step`)
- Start the Z80 running from any address (`run`)
- Clear the screen (`cls`)
- List available commands (`help`)

Watch this [YouTube video](https://www.youtube.com/watch?v=5hJ0k5ZuQRE) for a demo of the monitor software.