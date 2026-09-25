# `Emulator`

**Type:** class

Abstract base class defining the interface a concrete emulator must implement so it can be loaded and driven by Game/GameSelector.

## Functions

### `unknown(const std::string & filename)`

**Return type:** `void`

Load a program/ROM file into the emulator, ready to be run.

filename


Path to the ROM/program file to load.

**Source:** `src/emulator_schema/emulator.hh`

### `unknown()`

**Return type:** `int`

Run the emulator's main execution loop.

Implementation-defined exit code. By convention, returning 1 signals that the whole application should quit.

**Source:** `src/emulator_schema/emulator.hh`

### `unknown(SDL_Renderer * renderer)`

**Return type:** `void`

Provide the SDL renderer the emulator should draw to.

renderer


SDL renderer to use for video output.

**Source:** `src/emulator_schema/emulator.hh`

---

*Automatically generated from Doxygen XML.*
