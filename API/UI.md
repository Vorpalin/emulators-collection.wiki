# `UI`

**Type:** class

Owns the SDL2 window/renderer/font, the GameSelector, and drives the main input/render loop of the application.

## Functions

### `UI()`

Initialize SDL2, SDL_ttf, the window, renderer and font, and load the list of available games from the "games" directory.

**Source:** `src/ui/UI.hh`

### `~UI()`

Destroy the UI, including the SDL2 window, renderer, and font.

**Source:** `src/ui/UI.hh`

### `run()`

**Return type:** `void`

Run the main application loop (input handling + rendering) until the user quits or a launched game signals exit.

**Source:** `src/ui/UI.hh`

### `handleInput()`

**Return type:** `void`

Poll and dispatch pending SDL events (navigation, launch, quit).

**Source:** `src/ui/UI.hh`

### `render()`

**Return type:** `void`

Render one frame: title, game list with selection, and hints.

**Source:** `src/ui/UI.hh`

### `drawText(const std::string &text, int x, int y)`

**Return type:** `void`

Draw a line of text at the given position with the current font.

text


Text to draw. 




x


X coordinate, in pixels. 




y


Y coordinate, in pixels.

#### Parameters

| Name | Description |
|---|---|
| `text` | Text to draw. |
| `x` | X coordinate, in pixels. |
| `y` | Y coordinate, in pixels. |

**Source:** `src/ui/UI.hh`

### `updateFont(int winH)`

**Return type:** `void`

Recompute the font size based on window height and reload the font if the size changed.

winH


Current window height, in pixels.

#### Parameters

| Name | Description |
|---|---|
| `winH` | Current window height, in pixels. |

**Source:** `src/ui/UI.hh`

## Variables

### `GameSelector gameSelector`

Manages the list of games and the current selection.

### `std::vector< std::string > games`

Cached display names of all available games.

### `SDL_Window * window`

Main application window.

### `SDL_Renderer * renderer`

Renderer used for all drawing.

### `bool running`

Whether the main loop should keep running.

### `std::string fontPath`

Path to the TTF font asset.

### `int currentFontSize`

Currently loaded font point size.

### `TTF_Font * font`

Currently loaded font, used by drawText().

---

*Automatically generated from Doxygen XML.*
