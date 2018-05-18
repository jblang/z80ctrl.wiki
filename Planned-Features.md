Here are some items on my TODO list, just in the order they occurred to me, not necessarily the order I'll work on them:

- Monitor command to control Z80 clock rate.
- Monitor command to load and save binary files to and from memory.
- autoexec.bat file to be run by monitor at startup.
- Disk convenience commands for the monitor (erase files, create blank disk images, change directory, etc.)
- Implement DMA for disk emulation so that the AVR will copy an entire sector of data to memory at a time instead of one byte at a time. This should speed up the disk performance dramatically.  It will also require a custom CP/M BIOS so it will be a considerable effort.  
- Implement pass-through timer interrupts for the Z80. This will allow more accurate timing e.g., for playing music on Ed Brindley's sound board.  Due to the INT pin being on the IO expander, the minimum timing resolution will be limited, but sub-millisecond resolution should be doable. Microsecond resolution is probably not.
- Implement interrupt-driven serial with a ring buffer and software flow control (XON/XOFF).  The AVR doesn't support hardware flow control, and currently it's easy to overrun the buffer by sending data too fast (e.g., via copy/paste or XMODEM).
- Implement a second serial port so that debugging can be on a separate console from Z80 program output.
- Possibly implement PS/2 keyboard interface on Serial 2 header (mutually exclusive with above, configured via compile-time or run-time configuration).
- Fix bug that causes monitor CLI to go into an infinite loop spewing z80ctrl> repeatedly when the HALT button is pressed while the Z80 is outputting something.
- Add other SPI peripherals and implement I/O port interfaces to them for the Z80. Examples: real-time clock, GPIO, 7-segment display, LCD display, etc.
- Possibly emulate other disk formats or peripherals.
- Investigate RomWBW support.

 I would welcome suggestions for additional features (although I don't promise I will implement them myself). Please feel free to submit issues on GitHub. I would also be thrilled with pull requests, but if you're interested in working on anything, let's coordinate so we don't duplicate efforts.
