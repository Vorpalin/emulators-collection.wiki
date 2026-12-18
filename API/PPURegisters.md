# `PPURegisters`

**Type:** struct

PPU I/O registers (0xFF40-0xFF4B) with bit-field helpers.

Default values correspond to the state after the boot ROM has run.

## Functions

### `lcdEnabled() const`

**Return type:** `bool`

Bit 7: LCD on.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `windowTileMapHigh() const`

**Return type:** `bool`

Bit 6: window map at 0x9C00.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `windowEnabled() const`

**Return type:** `bool`

Bit 5: window on.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `bgWindowDataLow() const`

**Return type:** `bool`

Bit 4: BG/window tile data at 0x8000 (unsigned indices).

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `bgTileMapHigh() const`

**Return type:** `bool`

Bit 3: BG map at 0x9C00.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `spriteSize8x16() const`

**Return type:** `bool`

Bit 2: 8x16 sprites.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `spritesEnabled() const`

**Return type:** `bool`

Bit 1: sprites on.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `bgWindowEnabled() const`

**Return type:** `bool`

Bit 0: BG/window on.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `mode() const`

**Return type:** `Mode`

Current PPU mode (STAT bits 0-1).

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `setMode(Mode m)`

**Return type:** `void`

Sets the PPU mode bits (STAT bits 0-1), leaving other bits intact.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `lycInterruptEnabled() const`

**Return type:** `bool`

Bit 6: LYC=LY STAT interrupt.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `oamInterruptEnabled() const`

**Return type:** `bool`

Bit 5: mode 2 (OAM) STAT interrupt.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `vblankInterruptEnabled() const`

**Return type:** `bool`

Bit 4: mode 1 (VBlank) STAT interrupt.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `hblankInterruptEnabled() const`

**Return type:** `bool`

Bit 3: mode 0 (HBlank) STAT interrupt.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `coincidenceFlag() const`

**Return type:** `bool`

Bit 2: LY == LYC.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

## Variables

### `uint8_t lcdc`

0xFF40 - LCD Control

### `uint8_t stat`

0xFF41 - LCD Status

### `uint8_t scy`

0xFF42 - Scroll Y

### `uint8_t scx`

0xFF43 - Scroll X

### `uint8_t ly`

0xFF44 - Current scanline

### `uint8_t lyc`

0xFF45 - LY compare

### `uint8_t dma`

0xFF46 - OAM DMA source/start

### `uint8_t bgp`

0xFF47 - Background palette

### `uint8_t obp0`

0xFF48 - [Sprite](#sprite) palette 0

### `uint8_t obp1`

0xFF49 - [Sprite](#sprite) palette 1

### `uint8_t wy`

0xFF4A - Window Y position

### `uint8_t wx`

0xFF4B - Window X position (+7)

---

*Automatically generated from Doxygen XML.*
