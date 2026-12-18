# `Atari2600`

**Type:** class

Emulates an Atari 2600 console: owns the system bus ([CPU](#cpu), RIOT, TIA, cartridge) and the TIA audio engine.

## Inheritance

- `Console`

## Functions

### `Atari2600()`

Construct the emulator and wire up the audio write hook between the bus and the [TIAAudio](#tiaaudio) engine.

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `~Atari2600()=default`

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `Atari2600(const Atari2600 &)=delete`

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `operator=(const Atari2600 &)=delete`

**Return type:** `Atari2600 &`

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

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

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `reset()`

**Return type:** `void`

Reset the machine to its initial state (the ROM stays loaded).

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `stepFrame()`

**Return type:** `void`

Run the emulation for exactly one video frame, then return. Never blocks. Also produces the audio for that frame.

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `isHalted() const`

**Return type:** `bool`

True when the program ended (exit opcode, fatal error...).

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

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

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `width() const`

**Return type:** `int`

Current display width in pixels (may change at runtime).

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `height() const`

**Return type:** `int`

Current display height in pixels (may change at runtime).

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `framebuffer() const`

**Return type:** `const uint8_t *`

RGBA framebuffer ([width()](#width) * [height()](#height) * 4 bytes). Valid until the next call to [stepFrame()](#stepframe) / [reset()](#reset) / [loadProgram()](#loadprogram).

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `setAudioSampleRate(int hz)`

**Return type:** `void`

Set the output sample rate. Call before the first [stepFrame()](#stepframe).

- **hz**: Sample rate in Hz (e.g. 44100 or 48000).

#### Parameters

| Name | Description |
|---|---|
| `hz` | Sample rate in Hz (e.g. 44100 or 48000). |

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `audioFrameCount() const`

**Return type:** `std::size_t`

Number of stereo frames produced by the last [stepFrame()](#stepframe).

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `audioSamples() const`

**Return type:** `const float *`

Interleaved stereo samples (L,R,L,R...) in [-1, 1], with [audioFrameCount()](#audioframecount) * 2 floats. Valid until the next [stepFrame()](#stepframe).

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `saveState() const`

**Return type:** `std::string`

Save the current state of the emulator to a stream.

**Returns:** A string containing the serialized state.

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `loadState(const std::string &filename)`

**Return type:** `bool`

Load the state of the emulator from a stream.

- **json**: A string containing the serialized state.

**Returns:** true if the state was successfully loaded, false otherwise.

#### Parameters

| Name | Description |
|---|---|
| `json` | A string containing the serialized state. |

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `getState() const`

**Return type:** `Atari2600State`

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `setState(const Atari2600State &state)`

**Return type:** `void`

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `updateInput()`

**Return type:** `void`

Push the current joystick/switch state to the bus.

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `convertFrame()`

**Return type:** `void`

Convert the TIA color-index frame to the RGBA framebuffer.

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

### `generateAudio()`

**Return type:** `void`

Synthesize this frame's audio into audio_ (interleaved stereo).

**Source:** `src/emulators/console/atari2600/Atari2600.hh`

## Variables

### `constexpr int kMaxTicksPerFrame`

Safety cap on bus ticks per frame (a normal frame needs ~7000).

### `constexpr double kFrameRate`

NTSC frame rate used to size each frame's audio, as in the SDL version.

### `Atari2600Bus bus`

System bus: [CPU](#cpu), cartridge, RIOT and TIA.

### `TIAAudio audio`

TIA audio engine, fed via the bus's audio hook.

### `bool keys_`

Pressed state, indexed by Key.

### `std::vector< uint8_t > framebuffer_`

RGBA, [width()](#width) * [height()](#height) * 4 bytes.

### `double sampleRate_`

### `double sampleAcc_`

Fractional samples carried between frames.

### `std::vector< float > mono_`

Scratch buffer for [TIAAudio::generate()](#tiaaudiogenerate).

### `std::vector< float > audio_`

Interleaved stereo samples of last frame.

## Enumerations

### `Key`

Key indices accepted by [setKey()](#setkey).

- `kRight`: Joystick right.
- `kLeft`: Joystick left.
- `kDown`: Joystick down.
- `kUp`: Joystick up.
- `kFire`: Joystick fire button (player 0).
- `kReset`: [Console](#console) RESET switch.
- `kSelect`: [Console](#console) SELECT switch.

---

*Automatically generated from Doxygen XML.*
