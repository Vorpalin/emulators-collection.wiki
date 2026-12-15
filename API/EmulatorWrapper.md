# `EmulatorWrapper`

**Type:** class

WebAssembly bridge exposing the emulator core to JavaScript.

EmulatorWrapper provides the interface between the C++ emulator implementations and the web frontend through Emscripten bindings.
It is responsible for:
Instantiating the requested emulator.
Loading ROM data received from JavaScript.
Forwarding input, reset and frame execution requests.
Exposing the video framebuffer to JavaScript.
Exposing generated audio samples to JavaScript.
Configuring the audio sample rate.


The underlying emulator is owned through a std::unique_ptr and can be replaced when loading a different console type.
Supported emulator types are:
"chip8": CHIP-8.
"atari2600": Atari 2600.
"gameboy": Game Boy.
"nes": Nintendo Entertainment System.
"mastersystem": Sega Master System.
"gamegear": Sega Game Gear.
"megadrive": Sega Mega Drive / Genesis.


The pointers returned by framebufferPtr() and audioPtr() are addresses in the WebAssembly linear memory. They must be interpreted by the JavaScript side using the appropriate typed array.

## Functions

### `load(const std::string &type, const val &rom)`

**Return type:** `bool`

Creates and loads an emulator from a JavaScript ROM buffer.

The emulator implementation is selected from type. The ROM data contained in rom is copied to a C++ byte vector before being passed to the emulator.
If an audio sample rate has previously been configured with setSampleRate(), it is applied to the newly created emulator.
The new emulator only replaces the current one once the ROM has been accepted. If loading fails, the previously loaded emulator (if any) is left untouched, so a rejected ROM can never leave a half-initialised machine behind that stepFrame() would then run.


type


Emulator type to instantiate. 




rom


JavaScript array containing the ROM binary data.



true if the emulator type is supported and the ROM was loaded successfully, false otherwise.



false


If type does not correspond to a supported emulator. 




false


If the selected emulator fails to load the ROM.

#### Parameters

| Name | Description |
|---|---|
| `type` | Emulator type to instantiate. |
| `rom` | JavaScript array containing the ROM binary data. |

#### Returns

true if the emulator type is supported and the ROM was loaded successfully, false otherwise.

**Source:** `src/wasm/bindings.cc`

### `setSampleRate(int hz)`

**Return type:** `void`

Configures the audio sample rate.

The configured sample rate is stored so that it can also be applied to emulators loaded after this call.


hz


Audio sample rate in Hertz.

#### Parameters

| Name | Description |
|---|---|
| `hz` | Audio sample rate in Hertz. |

**Source:** `src/wasm/bindings.cc`

### `reset()`

**Return type:** `void`

Resets the currently loaded emulator.

Does nothing if no emulator has been loaded.

**Source:** `src/wasm/bindings.cc`

### `stepFrame()`

**Return type:** `void`

Executes one emulation frame.

Does nothing if no emulator has been loaded.

**Source:** `src/wasm/bindings.cc`

### `setKey(int key, bool pressed)`

**Return type:** `void`

Updates the state of an emulator input.

key


Key identifier understood by the currently loaded emulator. 




pressed


true if the key is pressed, false if it is released.

#### Parameters

| Name | Description |
|---|---|
| `key` | Key identifier understood by the currently loaded emulator. |
| `pressed` | true if the key is pressed, false if it is released. |

**Source:** `src/wasm/bindings.cc`

### `isHalted() const`

**Return type:** `bool`

Checks whether the current emulator has halted.

An unloaded emulator is considered halted.
true if no emulator is loaded or if the current emulator is halted, false otherwise.

#### Returns

true if no emulator is loaded or if the current emulator is halted, false otherwise.

**Source:** `src/wasm/bindings.cc`

### `width() const`

**Return type:** `int`

Returns the width of the current framebuffer.

Framebuffer width in pixels, or 0 if no emulator is loaded.

#### Returns

Framebuffer width in pixels, or 0 if no emulator is loaded.

**Source:** `src/wasm/bindings.cc`

### `height() const`

**Return type:** `int`

Returns the height of the current framebuffer.

Framebuffer height in pixels, or 0 if no emulator is loaded.

#### Returns

Framebuffer height in pixels, or 0 if no emulator is loaded.

**Source:** `src/wasm/bindings.cc`

### `framebufferPtr() const`

**Return type:** `uintptr_t`

Returns the address of the current video framebuffer.

The returned value is a byte address in WebAssembly linear memory. JavaScript can use this address to create a typed array view over the framebuffer.
WebAssembly memory address of the framebuffer, or 0 if no emulator is loaded.

The returned address is only valid while the underlying framebuffer remains allocated at that location.

#### Returns

WebAssembly memory address of the framebuffer, or 0 if no emulator is loaded.

**Source:** `src/wasm/bindings.cc`

### `audioFrameCount() const`

**Return type:** `int`

Returns the number of audio frames currently available.

Number of audio frames, or 0 if no emulator is loaded.

#### Returns

Number of audio frames, or 0 if no emulator is loaded.

**Source:** `src/wasm/bindings.cc`

### `audioPtr() const`

**Return type:** `uintptr_t`

Returns the address of the generated audio samples.

The returned value is a byte address in WebAssembly linear memory. JavaScript can use this address to access the generated audio samples.
WebAssembly memory address of the audio buffer, or 0 if no emulator is loaded.

The returned address is only valid while the underlying audio buffer remains allocated at that location.

#### Returns

WebAssembly memory address of the audio buffer, or 0 if no emulator is loaded.

**Source:** `src/wasm/bindings.cc`

### `loadState(std::string const &json)`

**Return type:** `bool`

**Source:** `src/wasm/bindings.cc`

### `saveState() const`

**Return type:** `std::string`

**Source:** `src/wasm/bindings.cc`

### `hasBattery() const`

**Return type:** `bool`

Tells whether the loaded cartridge has battery-backed RAM.

Only such cartridges (Game Boy, NES, Master System, Game Gear) keep an "in-game save".

**Source:** `src/wasm/bindings.cc`

### `saveRam() const`

**Return type:** `val`

Copies the battery RAM into a new JavaScript Uint8Array.

The returned array owns its data (it does not alias WebAssembly memory), so it stays valid after the emulator keeps running.

**Source:** `src/wasm/bindings.cc`

### `loadRam(const val &data)`

**Return type:** `bool`

Restores battery RAM previously returned by saveRam().

false


If there is no battery or the size does not match.

**Source:** `src/wasm/bindings.cc`

### `consumeRamDirty()`

**Return type:** `bool`

True if the game changed its battery RAM since the last call.

This is how the front-end notices that the game has saved.

**Source:** `src/wasm/bindings.cc`

## Variables

### `std::unique_ptr< Console > console_`

Currently loaded emulator instance.

Ownership is exclusive and automatically managed through std::unique_ptr.

### `int sampleRate_`

Audio sample rate to apply to the current and future emulators.

A value of 0 indicates that no explicit sample rate has been configured.

---

*Automatically generated from Doxygen XML.*
