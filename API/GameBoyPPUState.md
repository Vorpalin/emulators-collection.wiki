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

---

*Automatically generated from Doxygen XML.*
