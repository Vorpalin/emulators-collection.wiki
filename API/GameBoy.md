# `GameBoy`

**Type:** class

Top-level Game Boy system.

Owns the [GameBoyBus](#gameboybus) (which in turn owns the [CPU](#cpu), PPU, cartridge, timer, joypad, [APU](#apu)...) and implements the [Console](#console) interface. It has no SDL dependency: video is exposed as an RGBA framebuffer, audio as float PCM samples, and input goes through [setKey()](#setkey).

## Inheritance

- `Console`

## Functions

### `GameBoy()`

Constructs the emulator and its bus.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `~GameBoy()=default`

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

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

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `reset()`

**Return type:** `void`

Reset the machine to its initial state (the ROM stays loaded).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `stepFrame()`

**Return type:** `void`

Run the emulation for exactly one video frame, then return. Never blocks. Also produces the audio for that frame.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `isHalted() const`

**Return type:** `bool`

True when the program ended (exit opcode, fatal error...).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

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

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `hasBattery() const`

**Return type:** `bool`

True if the loaded cartridge keeps its RAM with a battery.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `saveRam() const`

**Return type:** `std::vector< uint8_t >`

Copy of the battery RAM (raw bytes, same layout as a `.sav` file).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `loadRam(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Restores battery RAM. Call after [loadProgram()](#loadprogram); the size must match.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `consumeRamDirty()`

**Return type:** `bool`

True if the program changed the battery RAM since the last call (that is how a front-end notices that the game has saved).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `width() const`

**Return type:** `int`

Current display width in pixels (may change at runtime).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `height() const`

**Return type:** `int`

Current display height in pixels (may change at runtime).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `framebuffer() const`

**Return type:** `const uint8_t *`

RGBA framebuffer ([width()](#width) * [height()](#height) * 4 bytes). Valid until the next call to [stepFrame()](#stepframe) / [reset()](#reset) / [loadProgram()](#loadprogram).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `setAudioSampleRate(int hz)`

**Return type:** `void`

Set the output sample rate. Call before the first [stepFrame()](#stepframe).

- **hz**: Sample rate in Hz (e.g. 44100 or 48000).

#### Parameters

| Name | Description |
|---|---|
| `hz` | Sample rate in Hz (e.g. 44100 or 48000). |

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `audioFrameCount() const`

**Return type:** `std::size_t`

Number of stereo frames produced by the last [stepFrame()](#stepframe).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `audioSamples() const`

**Return type:** `const float *`

Interleaved stereo samples (L,R,L,R...) in [-1, 1], with [audioFrameCount()](#audioframecount) * 2 floats. Valid until the next [stepFrame()](#stepframe).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `getBus()`

**Return type:** `GameBoyBus &`

Gives access to the system bus (useful for debugging/tests).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `getState() const`

**Return type:** `GameBoyState`

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `setState(const GameBoyState &state)`

**Return type:** `void`

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `saveState() const`

**Return type:** `std::string`

Save the current state of the emulator to a stream.

**Returns:** A string containing the serialized state.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `loadState(const std::string &json)`

**Return type:** `bool`

Load the state of the emulator from a stream.

- **json**: A string containing the serialized state.

**Returns:** true if the state was successfully loaded, false otherwise.

#### Parameters

| Name | Description |
|---|---|
| `json` | A string containing the serialized state. |

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `convertFrame()`

**Return type:** `void`

Convert the PPU's 2-bit shades to the RGBA framebuffer.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

## Variables

### `constexpr int kWidth`

### `constexpr int kHeight`

### `constexpr double kCpuHz`

T-cycles per second.

### `constexpr uint32_t kMaxCyclesPerStep`

Safety cap: if the LCD is off no frame is ever signalled, so give up after two frames' worth of T-cycles instead of looping forever.

### `GameBoyBus bus`

System bus, owner of all hardware components.

### `std::array< uint8_t, kWidth *kHeight *4 > framebuffer_`

RGBA output.

### `double cyclesPerSample_`

### `double phase_`

T-cycles since the last output sample.

### `double sumL_`

Cycle-weighted accumulators for the filter.

### `double sumR_`

### `double weight_`

### `std::vector< float > audio_`

Interleaved stereo samples of last frame.

## Enumerations

### `Key`

Key indices accepted by [setKey()](#setkey) (same values as [GameBoyController](#gameboycontroller)).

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
