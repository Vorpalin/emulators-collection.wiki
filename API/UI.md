# `UI`

**Type:** class

Owns the SDL2 window/renderer/font, the GameSelector, and drives the main input/render loop of the application.

## Functions

### `unknown()`

Initialize SDL2, SDL_ttf, the window, renderer and font, and load the list of available games from the "games" directory.

**Source:** `src/UI/UI.hh`

### `unknown()`

**Return type:** `void`

Run the main application loop (input handling + rendering) until the user quits or a launched game signals exit.

**Source:** `src/UI/UI.hh`

### `unknown()`

**Return type:** `void`

Poll and dispatch pending SDL events (navigation, launch, quit).

**Source:** `src/UI/UI.hh`

### `unknown()`

**Return type:** `void`

Render one frame: title, game list with selection, and hints.

**Source:** `src/UI/UI.hh`

### `unknown(const std::string & text, int x, int y)`

**Return type:** `void`

Draw a line of text at the given position with the current font.

text


Text to draw. 




x


X coordinate, in pixels. 




y


Y coordinate, in pixels.

**Source:** `src/UI/UI.hh`

### `unknown(int winH)`

**Return type:** `void`

Recompute the font size based on window height and reload the font if the size changed.

winH


Current window height, in pixels.

**Source:** `src/UI/UI.hh`

## Variables

### `GameSelector unknown`

Manages the list of games and the current selection.

### `std::vector< std::string > unknown`

Cached display names of all available games.

### `SDL_Window * unknown`

Main application window.

### `SDL_Renderer * unknown`

Renderer used for all drawing.

### `bool unknown`

Whether the main loop should keep running.

### `std::string unknown`

Path to the TTF font asset.

### `int unknown`

Currently loaded font point size.

### `TTF_Font * unknown`

Currently loaded font, used by drawText().

---

*Automatically generated from Doxygen XML.*
