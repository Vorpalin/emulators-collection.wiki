# `GameBoyPPUState`

**Type:** struct

Serializable state of the Game Boy PPU.

This structure holds the state of the PPU for the purpose of saving and loading the PPU's state.

## Variables

### `PPURegisters regs`

### `std::array< uint8_t, 0x2000 > vram`

### `std::array< uint8_t, 0xA0 > oam`

### `std::array< uint8_t, SCREEN_WIDTH *SCREEN_HEIGHT > framebuffer`

### `int dotCounter`

### `int windowLine`

Internal window line counter (see renderWindow*).

### `bool cgbMode`

### `std::array< uint8_t, 0x2000 > vram1`

VRAM bank 1 (tile data + BG attrs).

### `uint8_t vramBank`

VBK (0xFF4F) bank bit.

### `uint8_t bcps`

BCPS (0xFF68).

### `uint8_t ocps`

OCPS (0xFF6A).

### `uint8_t opri`

OPRI (0xFF6C).

### `std::array< uint8_t, 64 > bgPalette`

Background colour RAM.

### `std::array< uint8_t, 64 > objPalette`

[Sprite](#sprite) colour RAM.

### `std::array< uint16_t, SCREEN_WIDTH *SCREEN_HEIGHT > colorFramebuffer`

---

*Automatically generated from Doxygen XML.*
