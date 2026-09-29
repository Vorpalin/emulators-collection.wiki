# `GameBoy`

**Type:** class

## Inheritance

- `Emulator`

## Functions

### `GameBoy()`

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

### `~GameBoy()`

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

### `loadProgram(const std::string &filename)`

**Return type:** `void`

Load a program/ROM file into the emulator, ready to be run.

filename


Path to the ROM/program file to load.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM/program file to load. |

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

### `run()`

**Return type:** `int`

Run the emulator's main execution loop.

Implementation-defined exit code. By convention, returning 1 signals that the whole application should quit.

#### Returns

Implementation-defined exit code. By convention, returning 1 signals that the whole application should quit.

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

### `setRenderer(SDL_Renderer *renderer)`

**Return type:** `void`

Provide the SDL renderer the emulator should draw to.

renderer


SDL renderer to use for video output.

#### Parameters

| Name | Description |
|---|---|
| `renderer` | SDL renderer to use for video output. |

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

### `getBus()`

**Return type:** `GameBoyBus &`

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

### `handleInput()`

**Return type:** `void`

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

### `renderFrame()`

**Return type:** `void`

**Source:** `src/emulators/console/GameBoy/GameBoy.hh`

## Variables

### `GameBoyBus bus`

### `bool isRunning`

### `SDL_Renderer * renderer`

### `SDL_Texture * texture`

---

*Automatically generated from Doxygen XML.*
