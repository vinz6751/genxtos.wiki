EmuTOS is written for the Atari ST line of computers. As such it has the following dependencies:
* It needs a 50Hz/60Hz timer, usually provided by the Vertical BLank (VBL) interrupt (also called Start of Frame) for housekeeping things like echoing characters from the keyboard, mouse pointer, soundchip replay.
* It needs a 200Hz timer, for GEM mostly. The 50Hz timer can be emulated from that.
* It needs a routines for rendering a character in the frame buffer.

## Memory decoding
(to my knowledge)
The Atari ST ROM is located at the top of the address space, below the hardware registers. So the address 0000000 is decoded as the start of the ROM. The address decoding gives bus errors when
* trying to address the low RAM (< $800 is used for system variables) when not in supervisor mode,
* trying to write to the ROM
* trying to read or write the hardware registers when not in supervisor mode.
When a program gets a bus error, the OS tries to free up any memory block it own, close the files it, then kills the process.

