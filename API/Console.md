# `Console`

**Type:** class

Abstract base class defining the interface a concrete emulator must implement so it can be driven by any frontend.

## Functions

### `hasBattery() const`

**Return type:** `bool`

True if the loaded cartridge keeps its RAM with a battery.

**Source:** `src/emulators/console/Console.hh`

### `saveRam() const`

**Return type:** `std::vector< uint8_t >`

Copy of the battery RAM (raw bytes, same layout as a `.sav` file).

**Source:** `src/emulators/console/Console.hh`

### `loadRam(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Restores battery RAM. Call after [loadProgram()](#loadprogram); the size must match.

**Source:** `src/emulators/console/Console.hh`

### `consumeRamDirty()`

**Return type:** `bool`

True if the program changed the battery RAM since the last call (that is how a front-end notices that the game has saved).

**Source:** `src/emulators/console/Console.hh`

### `~Console()=default`

**Source:** `src/emulators/console/Console.hh`

### `loadProgram(const uint8_t *data, std::size_t size)=0`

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

**Source:** `src/emulators/console/Console.hh`

### `reset()=0`

**Return type:** `void`

Reset the machine to its initial state (the ROM stays loaded).

**Source:** `src/emulators/console/Console.hh`

### `stepFrame()=0`

**Return type:** `void`

Run the emulation for exactly one video frame, then return. Never blocks. Also produces the audio for that frame.

**Source:** `src/emulators/console/Console.hh`

### `isHalted() const =0`

**Return type:** `bool`

True when the program ended (exit opcode, fatal error...).

**Source:** `src/emulators/console/Console.hh`

### `setKey(int key, bool pressed)=0`

**Return type:** `void`

Update the state of a key/button.

- **key**: Emulator-specific key index.

- **pressed**: True when pressed, false when released.

#### Parameters

| Name | Description |
|---|---|
| `key` | Emulator-specific key index. |
| `pressed` | True when pressed, false when released. |

**Source:** `src/emulators/console/Console.hh`

### `width() const =0`

**Return type:** `int`

Current display width in pixels (may change at runtime).

**Source:** `src/emulators/console/Console.hh`

### `height() const =0`

**Return type:** `int`

Current display height in pixels (may change at runtime).

**Source:** `src/emulators/console/Console.hh`

### `framebuffer() const =0`

**Return type:** `const uint8_t *`

RGBA framebuffer ([width()](#width) * [height()](#height) * 4 bytes). Valid until the next call to [stepFrame()](#stepframe) / [reset()](#reset) / [loadProgram()](#loadprogram).

**Source:** `src/emulators/console/Console.hh`

### `setAudioSampleRate(int hz)=0`

**Return type:** `void`

Set the output sample rate. Call before the first [stepFrame()](#stepframe).

- **hz**: Sample rate in Hz (e.g. 44100 or 48000).

#### Parameters

| Name | Description |
|---|---|
| `hz` | Sample rate in Hz (e.g. 44100 or 48000). |

**Source:** `src/emulators/console/Console.hh`

### `audioFrameCount() const =0`

**Return type:** `std::size_t`

Number of stereo frames produced by the last [stepFrame()](#stepframe).

**Source:** `src/emulators/console/Console.hh`

### `audioSamples() const =0`

**Return type:** `const float *`

Interleaved stereo samples (L,R,L,R...) in [-1, 1], with [audioFrameCount()](#audioframecount) * 2 floats. Valid until the next [stepFrame()](#stepframe).

**Source:** `src/emulators/console/Console.hh`

### `saveState() const =0`

**Return type:** `std::string`

Save the current state of the emulator to a stream.

**Returns:** A string containing the serialized state.

**Source:** `src/emulators/console/Console.hh`

### `loadState(const std::string &json)=0`

**Return type:** `bool`

Load the state of the emulator from a stream.

- **json**: A string containing the serialized state.

**Returns:** true if the state was successfully loaded, false otherwise.

#### Parameters

| Name | Description |
|---|---|
| `json` | A string containing the serialized state. |

**Source:** `src/emulators/console/Console.hh`

---

*Automatically generated from Doxygen XML.*
