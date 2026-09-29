# `GameBoyPPU`

**Type:** class

## Functions

### `GameBoyPPU()`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `tick(uint8_t cycles)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `readMemory(uint16_t address)`

**Return type:** `uint8_t`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `writeMemory(uint16_t address, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `readVRAM(uint16_t addr) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `writeVRAM(uint16_t addr, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `readOAM(uint16_t addr) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `writeOAM(uint16_t addr, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `readRegister(uint16_t addr) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `writeRegister(uint16_t addr, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `framebuffer() const`

**Return type:** `const std::array< uint8_t, SCREEN_WIDTH *SCREEN_HEIGHT > &`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `onFrameReady(std::function< void()> callback)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `onVBlankInterrupt(std::function< void()> cb)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `onStatInterrupt(std::function< void()> cb)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `registers() const`

**Return type:** `const PPURegisters &`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `changeMode(Mode newMode)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `renderScanline()`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `renderBackgroundLine(int line)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `renderWindowLine(int line)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `renderSpritesLine(int line)`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `checkLYC()`

**Return type:** `void`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `getColorFromPalette(uint8_t paletteReg, uint8_t colorIndex) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

### `readTilePixel(uint16_t tileDataAddr, int tileX, int tileY) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/PPU/GameBoyPPU/GameBoyPPU.hh`

## Variables

### `PPURegisters regs_`

### `std::array< uint8_t, 0x2000 > vram`

### `std::array< uint8_t, 0xA0 > oam`

### `std::array< uint8_t, SCREEN_WIDTH *SCREEN_HEIGHT > framebuffer_`

### `int dotCounter_`

### `std::function< void()> frameReadyCallback_`

### `std::function< void()> vblankInterrupt_`

### `std::function< void()> statInterrupt_`

---

*Automatically generated from Doxygen XML.*
