# `Chip8`

**Type:** class

Emulates a CHIP-8 system: 4K memory, 16 general registers, a 64x32 (or 128x64 in high-resolution mode) monochrome display, a simple call stack, timers and a hex keypad, plus a square-wave beep via SDL audio.

## Inheritance

- `Console`

## Functions

### `Chip8()`

Construct a Chip8 instance with memory, registers and the font set initialized, ready to load a program.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `run()`

**Return type:** `int`

Run the emulator's main loop (input, timers, cycles, rendering) until the program halts or the user quits.

Implementation-defined exit code; by convention 1 signals the whole application should quit.

#### Returns

Implementation-defined exit code; by convention 1 signals the whole application should quit.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `loadProgram(const std::string &filename)`

**Return type:** `void`

Load a CHIP-8 program/ROM into memory starting at 0x200.

filename


Path to the ROM file to load.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM file to load. |

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `setRenderer(SDL_Renderer *renderer)`

**Return type:** `void`

Provide the SDL renderer used to draw the display.

renderer


SDL renderer to draw to.

#### Parameters

| Name | Description |
|---|---|
| `renderer` | SDL renderer to draw to. |

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `~Chip8()`

Destroy the emulator, shutting down audio if it was initialized.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `handleInput()`

**Return type:** `void`

Poll SDL events and update key states / quit flags.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `clearKeyStates()`

**Return type:** `void`

Clear all key-press states in the keypad array.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `updateTimers()`

**Return type:** `void`

Decrement the delay and sound timers, run at 60 Hz independently of the CPU cycle rate.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `drawGraphics()`

**Return type:** `void`

Render the current display buffer (gfx) to the screen.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `executeOpcode(uint16_t opcode)`

**Return type:** `void`

Decode and execute a single fetched opcode.

opcode


The 16-bit CHIP-8 opcode to execute.

#### Parameters

| Name | Description |
|---|---|
| `opcode` | The 16-bit CHIP-8 opcode to execute. |

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `cycle()`

**Return type:** `void`

Fetch, decode, and execute one instruction, advancing the program counter as needed.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `initAudio()`

**Return type:** `void`

Initialize SDL audio and open the device used for the beep tone.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `shutdownAudio()`

**Return type:** `void`

Close the audio device and shut down SDL audio if this instance initialized it.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `setBeep(bool on)`

**Return type:** `void`

Turn the beep tone on or off.

on


True to start beeping, false to stop.

#### Parameters

| Name | Description |
|---|---|
| `on` | True to start beeping, false to stop. |

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `audioCallback(void *userdata, Uint8 *stream, int len)`

**Return type:** `void`

SDL audio callback: synthesizes the beep square wave.

userdata


Pointer to the owning Chip8 instance. 




stream


Destination buffer, as raw bytes. 




len


Length of stream, in bytes.

#### Parameters

| Name | Description |
|---|---|
| `userdata` | Pointer to the owning Chip8 instance. |
| `stream` | Destination buffer, as raw bytes. |
| `len` | Length of stream, in bytes. |

**Source:** `src/emulators/console/chip8/Chip8.hh`

## Variables

### `SDL_AudioDeviceID audioDevice`

SDL audio device handle for the beep tone (0 if not open).

### `double gain`

Current output gain for the beep waveform.

### `double phase`

Running phase of the beep square wave.

### `std::atomic< bool > beepOn`

Whether the beep is currently sounding.

### `double sampleRate`

Audio sample rate, in Hz.

### `std::chrono::steady_clock::time_point beepUntil`

Time point at which the beep should stop.

### `uint8_t memory`

The CHIP-8 has 4K memory (4096 bytes).
Memory map:
0x000-0x1FF: CHIP-8 interpreter (contains the font set in this emulator).
0x050-0x0A0: Built-in 4x5 pixel font set (0-F).
0x200-0xFFF: Program ROM and work RAM.

### `uint8_t V`

16 general-purpose 8-bit registers (V0 to VF).

### `uint16_t I`

Index register, used for memory addressing.

### `uint16_t pc`

Program counter.

### `uint8_t gfx`

Display buffer (128x64 to support high-resolution mode).

### `uint8_t draw_flag`

Set when the display needs to be redrawn.

### `uint8_t delay_timer`

General-purpose delay timer, counts down at 60 Hz.

### `uint8_t sound_timer`

Sound timer; beeps while non-zero, counts down at 60 Hz.

### `uint16_t stack`

Call stack used to store return addresses for subroutine calls.

### `uint16_t sp`

Stack pointer, indexes into stack[].

### `uint8_t key`

State of the 16-key hexadecimal keypad (0x0-0xF).

### `uint8_t rpl`

RPL user flags (SCHIP persistent storage registers).

### `SDL_Renderer * renderer`

SDL renderer used for drawGraphics().

### `bool running`

Whether the emulator's main loop should keep running.

### `bool quit`

Set when the whole application should quit (e.g. window closed).

### `int returnValue`

Value returned by run() when the loop exits.

### `bool highResolutionMode`

True when SCHIP high-resolution (128x64) mode is active.

### `bool audioPaused`

True when the audio device is paused to save CPU.

### `int silentTicks`

Number of consecutive timer ticks with no sound.

---

*Automatically generated from Doxygen XML.*
