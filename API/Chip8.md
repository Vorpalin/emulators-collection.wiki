# `Chip8`

**Type:** class

Emulates a CHIP-8 system: 4K memory, 16 general registers, a 64x32 (or 128x64 in high-resolution mode) monochrome display, a simple call stack, timers and a hex keypad.

This class does not depend on SDL: video is exposed as an RGBA framebuffer, audio as float PCM samples, and input is received through [setKey()](#setkey).

## Inheritance

- `Console`

## Functions

### `Chip8()`

Construct a [Chip8](#chip8) instance with an empty memory and the font loaded.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `~Chip8()=default`

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `loadProgram(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Load a program/ROM from memory and reset the machine.

- **data**: Pointer to the ROM bytes.

- **size**: Number of bytes.

**Returns:** false if the ROM is invalid or too large.

#### Parameters

| Name | Description |
|---|---|
| `data` | Pointer to the ROM bytes. |
| `size` | Number of bytes. |

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `reset()`

**Return type:** `void`

Reset the machine to its initial state (the ROM stays loaded).

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `stepFrame()`

**Return type:** `void`

Run the emulation for exactly one video frame, then return. Never blocks. Also produces the audio for that frame.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `isHalted() const`

**Return type:** `bool`

True when the program ended (exit opcode, fatal error...).

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `setKey(int keyIndex, bool pressed)`

**Return type:** `void`

Update the state of a key/button.

- **key**: Emulator-specific key index.

- **pressed**: True when pressed, false when released.

#### Parameters

| Name | Description |
|---|---|
| `key` | Emulator-specific key index. |
| `pressed` | True when pressed, false when released. |

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `width() const`

**Return type:** `int`

Current display width in pixels (may change at runtime).

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `height() const`

**Return type:** `int`

Current display height in pixels (may change at runtime).

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `framebuffer() const`

**Return type:** `const uint8_t *`

RGBA framebuffer ([width()](#width) * [height()](#height) * 4 bytes). Valid until the next call to [stepFrame()](#stepframe) / [reset()](#reset) / [loadProgram()](#loadprogram).

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `setAudioSampleRate(int hz)`

**Return type:** `void`

Set the output sample rate. Call before the first [stepFrame()](#stepframe).

- **hz**: Sample rate in Hz (e.g. 44100 or 48000).

#### Parameters

| Name | Description |
|---|---|
| `hz` | Sample rate in Hz (e.g. 44100 or 48000). |

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `audioFrameCount() const`

**Return type:** `std::size_t`

Number of stereo frames produced by the last [stepFrame()](#stepframe).

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `audioSamples() const`

**Return type:** `const float *`

Interleaved stereo samples (L,R,L,R...) in [-1, 1], with [audioFrameCount()](#audioframecount) * 2 floats. Valid until the next [stepFrame()](#stepframe).

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `loadState(const std::string &json)`

**Return type:** `bool`

Load the state of the emulator from a stream.

- **json**: A string containing the serialized state.

**Returns:** true if the state was successfully loaded, false otherwise.

#### Parameters

| Name | Description |
|---|---|
| `json` | A string containing the serialized state. |

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `saveState() const`

**Return type:** `std::string`

Save the current state of the emulator to a stream.

**Returns:** A string containing the serialized state.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `resetState()`

**Return type:** `void`

Reset registers, memory (font only), display and timers.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `updateTimers()`

**Return type:** `void`

Decrement the delay and sound timers (called once per frame, 60 Hz).

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `renderFramebuffer()`

**Return type:** `void`

Convert the gfx buffer to the RGBA framebuffer.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `generateAudio()`

**Return type:** `void`

Synthesize this frame's audio samples into audio_.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `executeOpcode(uint16_t opcode)`

**Return type:** `void`

Decode and execute a single fetched opcode.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `cycle()`

**Return type:** `void`

Fetch, decode, and execute one instruction.

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `getState() const`

**Return type:** `Chip8State`

**Source:** `src/emulators/console/chip8/Chip8.hh`

### `setState(const Chip8State &state)`

**Return type:** `void`

**Source:** `src/emulators/console/chip8/Chip8.hh`

## Variables

### `constexpr int kCyclesPerFrame`

[CPU](#cpu) instructions executed per 60 Hz frame (~720 instructions/second).

### `constexpr int kBeepHoldFrames`

Minimum beep length, in frames (6 frames = 100 ms).

### `constexpr double kToneHz`

### `constexpr float kVolume`

### `constexpr double kRampSeconds`

anti-click fade

### `uint8_t memory`

CHIP-8 memory map:- 0x000-0x1FF: interpreter area (font set stored here).
- 0x050-0x0A0: built-in font set.
- 0x200-0xFFF: program ROM and work RAM.

### `uint8_t V`

General-purpose registers (V0 to VF).

### `uint16_t I`

Index register.

### `uint16_t pc`

Program counter.

### `uint8_t gfx`

Display buffer (128x64 for high-res mode).

### `uint8_t draw_flag`

Set when the framebuffer must be regenerated.

### `uint8_t delay_timer`

Delay timer, counts down at 60 Hz.

### `uint8_t sound_timer`

Sound timer; beeps while non-zero.

### `uint16_t stack`

Call stack.

### `uint16_t sp`

Stack pointer.

### `uint8_t key`

Current state of the hex keypad (1 = pressed).

### `uint8_t rpl`

RPL user flags (SCHIP persistent registers).

### `int lastPressedKey`

Last key pressed since the previous frame (-1 if none); used by FX0A.

### `bool halted`

True when the program ended or crashed.

### `bool highResolutionMode`

True when SCHIP 128x64 mode is active.

### `std::vector< uint8_t > rom_`

Copy of the loaded ROM, used by [reset()](#reset).

### `std::array< uint8_t, 128 *64 *4 > framebuffer_`

RGBA output, sized for the largest resolution.

### `double sampleRate_`

### `double sampleAcc_`

Fractional samples carried between frames.

### `double phase_`

Phase of the square wave, in [0, 1).

### `float gain_`

Current fade gain, in [0, 1].

### `int beepHoldFrames_`

Remaining frames of the minimum beep length.

### `bool beepOn_`

### `std::vector< float > audio_`

Interleaved stereo samples of last frame.

---

*Automatically generated from Doxygen XML.*
