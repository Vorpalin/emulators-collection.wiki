# `Nes`

**Type:** class

[Console](#console) front-end around [NesBus](#nesbus): frame stepping, RGBA output, stereo audio and save states.

Key indices (same layout as the Game Boy so front-ends can share their mappings): 0 Right, 1 Left, 2 Up, 3 Down, 4 A, 5 B, 6 Select, 7 Start.

## Inheritance

- `Console`

## Functions

### `Nes()`

**Source:** `src/emulators/console/nes/Nes.hh`

### `~Nes()=default`

**Source:** `src/emulators/console/nes/Nes.hh`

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

**Source:** `src/emulators/console/nes/Nes.hh`

### `reset()`

**Return type:** `void`

Reset the machine to its initial state (the ROM stays loaded).

**Source:** `src/emulators/console/nes/Nes.hh`

### `stepFrame()`

**Return type:** `void`

Run the emulation for exactly one video frame, then return. Never blocks. Also produces the audio for that frame.

**Source:** `src/emulators/console/nes/Nes.hh`

### `isHalted() const`

**Return type:** `bool`

True when the program ended (exit opcode, fatal error...).

**Source:** `src/emulators/console/nes/Nes.hh`

### `setKey(int key, bool pressed)`

**Return type:** `void`

Update the state of a key/button.

- **key**: Emulator-specific key index.

- **pressed**: True when pressed, false when released.

#### Parameters

| Name | Description |
|---|---|
| `key` | Emulator-specific key index. |
| `pressed` | True when pressed, false when released. |

**Source:** `src/emulators/console/nes/Nes.hh`

### `hasBattery() const`

**Return type:** `bool`

True if the loaded cartridge keeps its RAM with a battery.

**Source:** `src/emulators/console/nes/Nes.hh`

### `saveRam() const`

**Return type:** `std::vector< uint8_t >`

Copy of the battery RAM (raw bytes, same layout as a `.sav` file).

**Source:** `src/emulators/console/nes/Nes.hh`

### `loadRam(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Restores battery RAM. Call after [loadProgram()](#loadprogram); the size must match.

**Source:** `src/emulators/console/nes/Nes.hh`

### `consumeRamDirty()`

**Return type:** `bool`

True if the program changed the battery RAM since the last call (that is how a front-end notices that the game has saved).

**Source:** `src/emulators/console/nes/Nes.hh`

### `width() const`

**Return type:** `int`

Current display width in pixels (may change at runtime).

**Source:** `src/emulators/console/nes/Nes.hh`

### `height() const`

**Return type:** `int`

Current display height in pixels (may change at runtime).

**Source:** `src/emulators/console/nes/Nes.hh`

### `framebuffer() const`

**Return type:** `const uint8_t *`

RGBA framebuffer ([width()](#width) * [height()](#height) * 4 bytes). Valid until the next call to [stepFrame()](#stepframe) / [reset()](#reset) / [loadProgram()](#loadprogram).

**Source:** `src/emulators/console/nes/Nes.hh`

### `setAudioSampleRate(int hz)`

**Return type:** `void`

Set the output sample rate. Call before the first [stepFrame()](#stepframe).

- **hz**: Sample rate in Hz (e.g. 44100 or 48000).

#### Parameters

| Name | Description |
|---|---|
| `hz` | Sample rate in Hz (e.g. 44100 or 48000). |

**Source:** `src/emulators/console/nes/Nes.hh`

### `audioFrameCount() const`

**Return type:** `std::size_t`

Number of stereo frames produced by the last [stepFrame()](#stepframe).

**Source:** `src/emulators/console/nes/Nes.hh`

### `audioSamples() const`

**Return type:** `const float *`

Interleaved stereo samples (L,R,L,R...) in [-1, 1], with [audioFrameCount()](#audioframecount) * 2 floats. Valid until the next [stepFrame()](#stepframe).

**Source:** `src/emulators/console/nes/Nes.hh`

### `saveState() const`

**Return type:** `std::string`

Save the current state of the emulator to a stream.

**Returns:** A string containing the serialized state.

**Source:** `src/emulators/console/nes/Nes.hh`

### `loadState(const std::string &json)`

**Return type:** `bool`

Load the state of the emulator from a stream.

- **json**: A string containing the serialized state.

**Returns:** true if the state was successfully loaded, false otherwise.

#### Parameters

| Name | Description |
|---|---|
| `json` | A string containing the serialized state. |

**Source:** `src/emulators/console/nes/Nes.hh`

### `error() const`

**Return type:** `const std::string &`

Reason of the last failed [loadProgram()](#loadprogram).

**Source:** `src/emulators/console/nes/Nes.hh`

### `renderFrame()`

**Return type:** `void`

**Source:** `src/emulators/console/nes/Nes.hh`

## Variables

### `constexpr int kWidth`

### `constexpr int kHeight`

### `NesBus bus_`

### `bool loaded_`

### `std::array< uint8_t, kWidth *kHeight *4 > framebuffer_`

RGBA.

### `std::vector< float > audio_`

Interleaved stereo samples of last frame.

### `std::array< uint32_t, 512 > palette_`

64 colours x 8 emphasis modes.

## Enumerations

### `Key`

- `kRight`
- `kLeft`
- `kUp`
- `kDown`
- `kA`
- `kB`
- `kSelect`
- `kStart`

---

*Automatically generated from Doxygen XML.*
