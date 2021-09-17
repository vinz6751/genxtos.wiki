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
The keyboard input is done under interrupt: the keyboard's microprocessor (Toshiba 6301, referred to as Intelligtent KeyBoarD or IKBD) sends packets describing keyboard, mouse, date/time through a serial line to an 6805 UART connected to the 68301 MFP, which triggers an exception when a byte is received. The exception handler puts the bytes into a ring buffer (IOREC structure). The messages are well documented, e.g. [here](https://temlib.org/AtariForumWiki/index.php/Keyboard_Protocol).
Note: on the Atari ST, the exceptions from the IKBD's UART are shared with the MIDI UART, so the handler (see int_acia in bios/aciavecs.S) needs to interrogate both to see which has triggered the interrupt.
The cursor blinking is done from the VBL handler.
