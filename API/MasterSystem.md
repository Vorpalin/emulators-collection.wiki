# `MasterSystem`

**Type:** class

[Console](#console) front-end around [MasterSystemBus](#mastersystembus): frame stepping, RGBA output, stereo audio, battery RAM and save states.

Key indices (same layout as the Game Boy and NES so front-ends can share their mappings): 0 Right, 1 Left, 2 Up, 3 Down, 4 A, 5 B, 6 Select, 7 Start.

Key

Master System

Game Gear

A

Button 1

Button 1

B

Button 2

Button 2

Start

Pause (NMI)

Start

Select

unused

unused

Only controller 1 is exposed through [setKey()](#setkey).

The picture size follows the VDP: 256x192 (256x224 / 256x240 when a game selects the taller modes) on the Master System, 160x144 on the Game Gear. Timing is NTSC (60 Hz) unless setPAL(true) is called.

## Inheritance

- `Console`

## Functions

### `MasterSystem(SegaVDP::Model model=SegaVDP::Model::MasterSystem)`

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `~MasterSystem()=default`

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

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

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `reset()`

**Return type:** `void`

Reset the machine to its initial state (the ROM stays loaded).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `stepFrame()`

**Return type:** `void`

Run the emulation for exactly one video frame, then return. Never blocks. Also produces the audio for that frame.

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `isHalted() const`

**Return type:** `bool`

True when the program ended (exit opcode, fatal error...).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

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

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `width() const`

**Return type:** `int`

Current display width in pixels (may change at runtime).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `height() const`

**Return type:** `int`

Current display height in pixels (may change at runtime).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `framebuffer() const`

**Return type:** `const uint8_t *`

RGBA framebuffer ([width()](#width) * [height()](#height) * 4 bytes). Valid until the next call to [stepFrame()](#stepframe) / [reset()](#reset) / [loadProgram()](#loadprogram).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `setAudioSampleRate(int hz)`

**Return type:** `void`

Set the output sample rate. Call before the first [stepFrame()](#stepframe).

- **hz**: Sample rate in Hz (e.g. 44100 or 48000).

#### Parameters

| Name | Description |
|---|---|
| `hz` | Sample rate in Hz (e.g. 44100 or 48000). |

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `audioFrameCount() const`

**Return type:** `std::size_t`

Number of stereo frames produced by the last [stepFrame()](#stepframe).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `audioSamples() const`

**Return type:** `const float *`

Interleaved stereo samples (L,R,L,R...) in [-1, 1], with [audioFrameCount()](#audioframecount) * 2 floats. Valid until the next [stepFrame()](#stepframe).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `saveState() const`

**Return type:** `std::string`

Save the current state of the emulator to a stream.

**Returns:** A string containing the serialized state.

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `loadState(const std::string &json)`

**Return type:** `bool`

Load the state of the emulator from a stream.

- **json**: A string containing the serialized state.

**Returns:** true if the state was successfully loaded, false otherwise.

#### Parameters

| Name | Description |
|---|---|
| `json` | A string containing the serialized state. |

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `hasBattery() const`

**Return type:** `bool`

True if the loaded cartridge keeps its RAM with a battery.

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `saveRam() const`

**Return type:** `std::vector< uint8_t >`

Copy of the battery RAM (raw bytes, same layout as a `.sav` file).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `loadRam(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Restores battery RAM. Call after [loadProgram()](#loadprogram); the size must match.

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `consumeRamDirty()`

**Return type:** `bool`

True if the program changed the battery RAM since the last call (that is how a front-end notices that the game has saved).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `setPAL(bool pal)`

**Return type:** `void`

Selects 50 Hz (PAL) or 60 Hz (NTSC) timing.

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `error() const`

**Return type:** `const std::string &`

Reason of the last failed [loadProgram()](#loadprogram).

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

### `renderFrame()`

**Return type:** `void`

**Source:** `src/emulators/console/master_system/MasterSystem.hh`

## Variables

### `constexpr int kMaxWidth`

### `constexpr int kMaxHeight`

### `MasterSystemBus bus_`

### `bool loaded_`

### `int sampleRate_`

### `std::array< uint8_t, kMaxWidth *kMaxHeight *4 > framebuffer_`

RGBA, laid out with the *current* [width()](#width) as the row pitch.

### `std::vector< float > audio_`

Interleaved stereo samples of last frame.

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
