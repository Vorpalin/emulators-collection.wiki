# `GameBoy`

**Type:** class

Top-level Game Boy system.

Owns the GameBoyBus (which in turn owns the CPU, PPU, cartridge, timer, joypad...) and implements the Console interface: ROM loading, main loop, input handling and rendering through SDL.

## Inheritance

- `Console`

## Functions

### `GameBoy()`

Constructs the emulator and its bus.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `~GameBoy()`

Destroys the emulator and releases SDL resources.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `loadProgram(const std::string &filename)`

**Return type:** `void`

Loads a ROM file into the cartridge.

filename


Path to the .gb ROM file.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the .gb ROM file. |

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `reset()`

**Return type:** `void`

Resets the whole system (bus, CPU, PPU, ...) to power-on state.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `run()`

**Return type:** `int`

Runs the main emulation loop until the user quits.

Process-style exit code (0 on success).

#### Returns

Process-style exit code (0 on success).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `setRenderer(SDL_Renderer *renderer)`

**Return type:** `void`

Sets the SDL renderer used to display frames.

renderer


SDL renderer (not owned).

#### Parameters

| Name | Description |
|---|---|
| `renderer` | SDL renderer (not owned). |

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `getBus()`

**Return type:** `GameBoyBus &`

Gives access to the system bus (useful for debugging/tests).

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `openAudio()`

**Return type:** `void`

Opens the audio device (once) and stores the granted rate.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `closeAudio()`

**Return type:** `void`

Closes the audio device and releases the SDL audio reference.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `handleInput()`

**Return type:** `void`

Polls SDL events and forwards key states to the joypad.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

### `renderFrame()`

**Return type:** `void`

Uploads the PPU framebuffer to the texture and presents it.

**Source:** `src/emulators/console/game_boy/GameBoy.hh`

## Variables

### `GameBoyBus bus`

System bus, owner of all hardware components.

### `bool isRunning`

Main loop flag; set to false to quit.

### `SDL_Renderer * renderer`

SDL renderer (not owned).

### `SDL_Texture * texture`

Streaming texture holding the frame.

### `SDL_AudioDeviceID audioDevice`

Output device (0 = no audio).

### `bool audioSubsystem`

True if we hold an SDL audio ref.

### `int sampleRate`

Rate actually granted by the device.

---

*Automatically generated from Doxygen XML.*
