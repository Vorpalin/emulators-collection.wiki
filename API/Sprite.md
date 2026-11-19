# `Sprite`

**Type:** struct

One 4-byte OAM entry.

## Functions

### `cgbPalette() const`

**Return type:** `int`

Bits 0-2.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `cgbVramBank() const`

**Return type:** `int`

Bit 3.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `priorityBehindBG() const`

**Return type:** `bool`

Bit 7: drawn behind BG colors 1-3.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `flipY() const`

**Return type:** `bool`

Bit 6: vertical flip.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `flipX() const`

**Return type:** `bool`

Bit 5: horizontal flip.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `paletteOBP1() const`

**Return type:** `bool`

Bit 4: uses OBP1 instead of OBP0.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

## Variables

### `uint8_t y`

Y position + 16 (on-screen Y = y - 16).

### `uint8_t x`

X position + 8 (on-screen X = x - 8).

### `uint8_t tileIndex`

Tile index in VRAM.

### `uint8_t attributes`

Flags (priority, flip, palette).

---

*Automatically generated from Doxygen XML.*
