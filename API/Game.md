# `Game`

**Type:** class

Wraps a ROM file on disk together with the Emulator implementation appropriate for its file extension (e.g. ".ch8" -> Chip8, ".a26" -> Atari2600).

## Functions

### `Game(const std::string &file, const std::string &dir)`

Construct a Game from a file name and its containing directory.

The file extension determines which Emulator implementation is instantiated. If the extension is not recognized, no emulator is created and loadGame() becomes a no-op.


file


Name of the ROM file (including extension), without the directory path. 




dir


Directory containing the ROM file.

#### Parameters

| Name | Description |
|---|---|
| `file` | Name of the ROM file (including extension), without the directory path. |
| `dir` | Directory containing the ROM file. |

**Source:** `src/game/Game.hh`

### `getName()`

**Return type:** `std::string`

Get the display name of the game (file name without extension).

The game's name.

#### Returns

The game's name.

**Source:** `src/game/Game.hh`

### `loadGame(SDL_Renderer *renderer)`

**Return type:** `int`

Load the ROM into the underlying emulator and run it.

renderer


SDL renderer the emulator should draw to. 



The emulator's run() result, or 0 if no emulator was created for this game's file type.

#### Parameters

| Name | Description |
|---|---|
| `renderer` | SDL renderer the emulator should draw to. |

#### Returns

The emulator's run() result, or 0 if no emulator was created for this game's file type.

**Source:** `src/game/Game.hh`

## Variables

### `std::string name`

Display name (file name without extension).

### `std::string path`

Full path to the ROM file on disk.

### `std::function< std::unique_ptr< Console >()> emulatorFactory`

Factory function to create the appropriate emulator.

---

*Automatically generated from Doxygen XML.*
