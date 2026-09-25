# `Atari2600`

**Type:** class

Emulates an Atari 2600 console: owns the system bus (CPU, RIOT, TIA, cartridge), an SDL texture used to display the TIA's frame buffer, and the TIA audio engine.

## Inheritance

- `Emulator`

## Functions

### `unknown()`

Construct the emulator and wire up the audio write hook between the bus and the TIAAudio engine.

**Source:** `src/emulators/console/Atari2600/Atari2600.hh`

### `unknown()`

Destroy the emulator, releasing SDL resources (texture, audio).

**Source:** `src/emulators/console/Atari2600/Atari2600.hh`

### `unknown()`

**Return type:** `int`

Run the emulator's main loop: step the bus, present completed frames, and update audio, until the program halts or the user quits.

Implementation-defined exit code; by convention 1 signals the whole application should quit.

**Source:** `src/emulators/console/Atari2600/Atari2600.hh`

### `unknown(const std::string & filename)`

**Return type:** `void`

Load a cartridge ROM into the bus, ready to be run.

filename


Path to the ROM file to load.

**Source:** `src/emulators/console/Atari2600/Atari2600.hh`

### `unknown(SDL_Renderer * renderer)`

**Return type:** `void`

Provide the SDL renderer used to display the emulated video output, and (re)create the frame texture for it.

renderer


SDL renderer to draw to.

**Source:** `src/emulators/console/Atari2600/Atari2600.hh`

### `unknown()`

**Return type:** `void`

Reset the bus (CPU, RIOT, TIA, cartridge) to its power-up state.

**Source:** `src/emulators/console/Atari2600/Atari2600.hh`

### `unknown()`

**Return type:** `void`

Upload the TIA's current frame buffer into frameTexture and present it via the renderer.

**Source:** `src/emulators/console/Atari2600/Atari2600.hh`

## Variables

### `Atari2600Bus unknown`

System bus: CPU, cartridge, RIOT and TIA.

### `SDL_Renderer * unknown`

SDL renderer used to present frames.

### `SDL_Texture * unknown`

Texture the TIA frame buffer is uploaded into each frame.

### `TIAAudio unknown`

TIA audio engine, fed via the bus's audio write hook.

### `bool unknown`

Whether the main loop should keep running.

---

*Automatically generated from Doxygen XML.*
