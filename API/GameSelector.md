# `GameSelector`

**Type:** class

Scans a directory for game/ROM files, builds a Game for each one, and exposes navigation between them.

## Functions

### `GameSelector(std::string gamesDirectory)`

Construct a GameSelector by scanning a directory for game files.

A Game instance is created for every regular file found in the directory; the selection starts at index 0.


gamesDirectory


Path to the directory containing game/ROM files.

#### Parameters

| Name | Description |
|---|---|
| `gamesDirectory` | Path to the directory containing game/ROM files. |

**Source:** `src/game_selector/game_selector.hh`

### `nextGame()`

**Return type:** `void`

Move the selection to the next game, wrapping around at the end of the list.

**Source:** `src/game_selector/game_selector.hh`

### `previousGame()`

**Return type:** `void`

Move the selection to the previous game, wrapping around at the start of the list.

**Source:** `src/game_selector/game_selector.hh`

### `selectGame(SDL_Renderer *renderer)`

**Return type:** `int`

Load and run the currently selected game.

renderer


SDL renderer the game's emulator should draw to. 



The result of Game::loadGame(), or 0 if there are no games.

#### Parameters

| Name | Description |
|---|---|
| `renderer` | SDL renderer the game's emulator should draw to. |

#### Returns

The result of Game::loadGame(), or 0 if there are no games.

**Source:** `src/game_selector/game_selector.hh`

### `getGames()`

**Return type:** `std::vector< std::string >`

Get the display names of all available games, in load order.

Vector of game names.

#### Returns

Vector of game names.

**Source:** `src/game_selector/game_selector.hh`

### `getSelectedGameIndex()`

**Return type:** `int`

Get the index of the currently selected game.

Index into the games list.

#### Returns

Index into the games list.

**Source:** `src/game_selector/game_selector.hh`

## Variables

### `std::vector< std::unique_ptr< Game > > games`

All games found in the games directory.

### `int selectedGameIndex`

Index of the currently selected game.

---

*Automatically generated from Doxygen XML.*
