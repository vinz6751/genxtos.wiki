There are some notes about EmuTOS which can help understand where it's coming from and how to translate to the C256 GenX with 68k CPU board.

EmuTOS is written for the Atari ST line of computers. As such it has the following dependencies:
* It needs a 50Hz/60Hz timer, usually provided by the Vertical BLank (VBL) interrupt (also called Start of Frame) for housekeeping things like echoing characters from the keyboard, mouse pointer.
* It needs a 200Hz timer, for sound replay, for GEM mostly. The 50Hz timer can be emulated from that.
* It needs a routines for rendering a character in the frame buffer.

## Memory decoding
(to my knowledge)
The Atari ST ROM is located towards the top of the address space (FC0000 on the ST, EC0000 on the STE). So the address 0000000 is decoded as the start of the ROM. The address decoding gives bus errors when
* trying to write the low RAM (<$800) when not in supervisor mode as it's used for system variables,
* trying to write to the ROM
* trying to read or write the hardware registers when not in supervisor mode.
When a program gets a bus error, the OS calls a routine _etv_timer at $408 to give a chance to a program to recover, then frees up any memory block it own, close the files it, then kills the process.

## Transient Program Area
The TPA is the memory available for programs to run. At boot, the OS allocate memory for its own needs (e.g. file system management, memory management, process management), the video frame buffer, then the rest of the memory is available for programs to use and allocate memory from (through Malloc).

## Loading of programs
The OS is single tasking. When a process is launched, some memory is allocated to create a process descriptor (called PD in the code, also referred to as BASEPAGE), environment string, command line string. Then the program header is loaded, which indicates the offset of the text (program) segment, initialized data segment, non-initialized bss segment , and symbols table. The relocation table starts after the symbols. Memory is allocated to load the program, then relocation is performed and control is given to the program.
The OS keeps track of what is the current running program, so that it knows which memory blocks belong to which program. Likewise, it duplicate file handles for opened programs so it knows which program has which file handles. This enables it to clean things up when the program exits (gracefully or not).

## Console management
### Text output
The BIOS includes low-level graphic routines, which can manage character output, drawing lines, blitting, and mouse/sprite (one bitplane) management. These are called through the handler of the LineA exception handler. The higher level graphic system VDI partly relies on the LineA too. The BIOS uses that so it can output characters to the screen even before the GEM (AES+VDI) is launched.

### Keyboard and mouse input
The keyboard input is done under interrupt: the keyboard's microprocessor (Toshiba 6301, referred to as Intelligtent KeyBoarD or IKBD) sends packets describing keyboard, mouse, date/time through a serial line to an 6805 UART connected to the MFP68901 , which triggers an exception when a byte is received. The exception handler puts the bytes into a ring buffer (IOREC structure). The messages are well documented, e.g. [here](https://temlib.org/AtariForumWiki/index.php/Keyboard_Protocol).
Note: on the Atari ST, the exceptions from the IKBD's UART are shared with the MIDI UART (both are a 6805), so the handler (see int_acia in bios/aciavecs.S) needs to interrogate both to see which has triggered the interrupt.
The cursor blinking is done from the VBL handler.

## Timers
In the Atari ST, there are 4 timers (A,B,C,D), all provided by the MFP68901. Timer B is used to count Horizontal Blank Interrupts, Timer C is the 200Hz system timer (also used by GEM), Timer D is used by the 68901 UART (serial port of the computer), so only timer A is normally free for user programs.
The timer C is a 200Hz timer is used as system tick counter, key repeat management, and is also used by the GEM as it calls an evt_timer routine from there. The handler is in bios/vectors.S _int_timerc.

The related timer support in the OS is: 
* The BIOS's _hz_200 [system variable](https://freemint.github.io/tos.hyp/en/bios_sysvars.html) at $4ba, which is an ever increasing counter at 200Hz
* The XBIOS's [Xbtimer](https://freemint.github.io/tos.hyp/en/xbios_datetime.html#Xbtimer)
* The AES's [evnt_timer](https://freemint.github.io/tos.hyp/en/evnt.html#evnt_timer)

## Video hardware
The ST has a 32000 bytes frame buffer organise in "blocks" of 16 pixels. The colours of the pixels represent a colour number in the palette. Each bit of that colour number is defined in a "bit plane". These bit planes are consecutive in memory. E.g. for a 1 bit plane (black and white) mode, a block of 16 pixeles has one bit plane, so 2 bytes are enough to represent 16 pixels.
In ST-Low (320/200 16 colours), to code the 16 colours, there are 4 bit planes needed so the layout would be 
aabbccddeeffgghh
aa: most significant bytes of the colour number of the first group of 16 pixels
bb: 2-nd most significant bytes of the colour number of the first group of 16 pixels
cc: 3rd..
dd: 4th..
ee: most significant bytes of the colour number of the second group of 16 pixels
ff: 2nd most significant bytes of the colour number of the first group of 16 pixels
...
Note: the Falcon has 256 colour modes with 8 bit planes, but the "true colour" (15bit) mode is chunky (1 word per pixel).
Nice tricks from ray/.tscc [here](http://s390174849.online.de/ray.tscc.de/c2p_I.htm)
