# `Chip8`

**Type:** class

Emulates a CHIP-8 system: 4K memory, 16 general registers, a 64x32 (or 128x64 in high-resolution mode) monochrome display, a simple call stack, timers and a hex keypad, plus a square-wave beep via SDL audio.

## Inheritance

- `Emulator`

## Functions

### `unknown()`

Construct a Chip8 instance with memory, registers and the font set initialized, ready to load a program.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

**Return type:** `int`

Run the emulator's main loop (input, timers, cycles, rendering) until the program halts or the user quits.

Implementation-defined exit code; by convention 1 signals the whole application should quit.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown(const std::string & filename)`

**Return type:** `void`

Load a CHIP-8 program/ROM into memory starting at 0x200.

filename


Path to the ROM file to load.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown(SDL_Renderer * renderer)`

**Return type:** `void`

Provide the SDL renderer used to draw the display.

renderer


SDL renderer to draw to.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

Destroy the emulator, shutting down audio if it was initialized.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

**Return type:** `void`

Poll SDL events and update key states / quit flags.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

**Return type:** `void`

Clear all key-press states in the keypad array.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

**Return type:** `void`

Decrement the delay and sound timers, run at 60 Hz independently of the CPU cycle rate.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

**Return type:** `void`

Render the current display buffer (gfx) to the screen.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown(uint16_t opcode)`

**Return type:** `void`

Decode and execute a single fetched opcode.

opcode


The 16-bit CHIP-8 opcode to execute.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

**Return type:** `void`

Fetch, decode, and execute one instruction, advancing the program counter as needed.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

**Return type:** `void`

Initialize SDL audio and open the device used for the beep tone.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown()`

**Return type:** `void`

Close the audio device and shut down SDL audio if this instance initialized it.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown(bool on)`

**Return type:** `void`

Turn the beep tone on or off.

on


True to start beeping, false to stop.

**Source:** `src/emulators/console/chip_8/chip8.hh`

### `unknown(void * userdata, Uint8 * stream, int len)`

**Return type:** `void`

SDL audio callback: synthesizes the beep square wave.

userdata


Pointer to the owning Chip8 instance. 




stream


Destination buffer, as raw bytes. 




len


Length of stream, in bytes.

**Source:** `src/emulators/console/chip_8/chip8.hh`

## Variables

### `SDL_AudioDeviceID unknown`

SDL audio device handle for the beep tone (0 if not open).

### `double unknown`

Current output gain for the beep waveform.

### `double unknown`

Running phase of the beep square wave.

### `std::atomic< bool > unknown`

Whether the beep is currently sounding.

### `double unknown`

Audio sample rate, in Hz.

### `std::chrono::steady_clock::time_point unknown`

Time point at which the beep should stop.

### `uint8_t unknown`

The CHIP-8 has 4K memory (4096 bytes).
Memory map:
0x000-0x1FF: CHIP-8 interpreter (contains the font set in this emulator).
0x050-0x0A0: Built-in 4x5 pixel font set (0-F).
0x200-0xFFF: Program ROM and work RAM.

### `uint8_t unknown`

16 general-purpose 8-bit registers (V0 to VF).

### `uint16_t unknown`

Index register, used for memory addressing.

### `uint16_t unknown`

Program counter.

### `uint8_t unknown`

Display buffer (128x64 to support high-resolution mode).

### `uint8_t unknown`

Set when the display needs to be redrawn.

### `uint8_t unknown`

General-purpose delay timer, counts down at 60 Hz.

### `uint8_t unknown`

Sound timer; beeps while non-zero, counts down at 60 Hz.

### `uint16_t unknown`

Call stack used to store return addresses for subroutine calls.

### `uint16_t unknown`

Stack pointer, indexes into stack[].

### `uint8_t unknown`

State of the 16-key hexadecimal keypad (0x0-0xF).

### `uint8_t unknown`

RPL user flags (SCHIP persistent storage registers).

### `SDL_Renderer * unknown`

SDL renderer used for drawGraphics().

### `bool unknown`

Whether the emulator's main loop should keep running.

### `bool unknown`

Set when the whole application should quit (e.g. window closed).

### `int unknown`

Value returned by run() when the loop exits.

### `bool unknown`

True when SCHIP high-resolution (128x64) mode is active.

---

*Automatically generated from Doxygen XML.*
