Here are some items on my TODO list, just in the order they occurred to me, not necessarily the order I'll work on them:

- Disk convenience commands for the monitor (erase files, change directory, etc.)
- Implement pass-through timer interrupts for the Z80. This will allow more accurate timing e.g., for playing music on Ed Brindley's sound board.  Due to the INT pin being on the IO expander, the minimum timing resolution will be limited, but sub-millisecond resolution should be doable. Microsecond resolution is probably not.
- Possibly implement PS/2 keyboard interface on Serial 2 header (mutually exclusive with second serial port, configured via compile-time configuration).
- Add other SPI peripherals and implement I/O port interfaces to them for the Z80. Examples: real-time clock, GPIO, 7-segment display, LCD display, etc.
- Possibly emulate other disk formats or peripherals.
- Add support for more disk formats to the disk emulation.

 I would welcome suggestions for additional features (although I don't promise I will implement them myself). Please feel free to submit issues on GitHub. I would also be thrilled with pull requests, but if you're interested in working on anything, let's coordinate so we don't duplicate efforts.
