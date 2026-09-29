# `Console`

**Type:** class

Abstract base class defining the interface a concrete emulator must implement so it can be loaded and driven by Game/GameSelector.

## Functions

### `loadProgram(const std::string &filename)=0`

**Return type:** `void`

Load a program/ROM file into the emulator, ready to be run.

filename


Path to the ROM/program file to load.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM/program file to load. |

**Source:** `src/emulators/console/Console.hh`

### `~Console()=default`

Destructor for the Console class.

**Source:** `src/emulators/console/Console.hh`

### `run()=0`

**Return type:** `int`

Run the emulator's main execution loop.

Implementation-defined exit code. By convention, returning 1 signals that the whole application should quit.

#### Returns

Implementation-defined exit code. By convention, returning 1 signals that the whole application should quit.

**Source:** `src/emulators/console/Console.hh`

### `setRenderer(SDL_Renderer *renderer)=0`

**Return type:** `void`

Provide the SDL renderer the emulator should draw to.

renderer


SDL renderer to use for video output.

#### Parameters

| Name | Description |
|---|---|
| `renderer` | SDL renderer to use for video output. |

**Source:** `src/emulators/console/Console.hh`

---

*Automatically generated from Doxygen XML.*
