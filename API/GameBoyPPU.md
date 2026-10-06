# `GameBoyPPU`

**Type:** class

Scanline-based PPU: VRAM, OAM, LCD registers and rendering.

Each scanline lasts 456 dots and goes through OAM scan, drawing and HBlank; lines 144-153 are VBlank. The PPU renders each scanline (background, window, sprites) into a 160x144 framebuffer, and notifies the rest of the system through callbacks (frame ready, VBlank and STAT interrupts).

## Functions

### `onVBlankInterrupt(std::function< void()> cb)`

**Return type:** `void`

Registers the callback raised for the VBlank interrupt.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `onStatInterrupt(std::function< void()> cb)`

**Return type:** `void`

Registers the callback raised for the STAT interrupt.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `GameBoyPPU()`

Constructs the PPU in its post-boot state.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `reset()`

**Return type:** `void`

Resets registers, memories, framebuffer and timing.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `tick(uint8_t cycles)`

**Return type:** `void`

Advances the PPU state machine.

cycles


Number of dots (PPU clock cycles) elapsed.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Number of dots (PPU clock cycles) elapsed. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

Reads from the PPU-owned address space (VRAM, OAM, registers).

address


Bus address. 



Byte read.

#### Parameters

| Name | Description |
|---|---|
| `address` | Bus address. |

#### Returns

Byte read.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Writes to the PPU-owned address space (VRAM, OAM, registers).

address


Bus address. 




value


Byte to write.

#### Parameters

| Name | Description |
|---|---|
| `address` | Bus address. |
| `value` | Byte to write. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `readVRAM(uint16_t addr) const`

**Return type:** `uint8_t`

Reads VRAM.

addr


Bus address in 0x8000-0x9FFF.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Bus address in 0x8000-0x9FFF. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `writeVRAM(uint16_t addr, uint8_t value)`

**Return type:** `void`

Writes VRAM.

addr


Bus address in 0x8000-0x9FFF.




value


Byte to write.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Bus address in 0x8000-0x9FFF. |
| `value` | Byte to write. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `readOAM(uint16_t addr) const`

**Return type:** `uint8_t`

Reads OAM.

addr


Bus address in 0xFE00-0xFE9F.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Bus address in 0xFE00-0xFE9F. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `writeOAM(uint16_t addr, uint8_t value)`

**Return type:** `void`

Writes OAM.

addr


Bus address in 0xFE00-0xFE9F.




value


Byte to write.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Bus address in 0xFE00-0xFE9F. |
| `value` | Byte to write. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `readRegister(uint16_t addr) const`

**Return type:** `uint8_t`

Reads a PPU register.

addr


Bus address in 0xFF40-0xFF4B.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Bus address in 0xFF40-0xFF4B. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `writeRegister(uint16_t addr, uint8_t value)`

**Return type:** `void`

Writes a PPU register.

addr


Bus address in 0xFF40-0xFF4B. 




value


Byte to write.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Bus address in 0xFF40-0xFF4B. |
| `value` | Byte to write. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `framebuffer() const`

**Return type:** `const std::array< uint8_t, SCREEN_WIDTH *SCREEN_HEIGHT > &`

Returns the current framebuffer.

160x144 array, one byte per pixel (palette-resolved shade).

#### Returns

160x144 array, one byte per pixel (palette-resolved shade).

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `onFrameReady(std::function< void()> callback)`

**Return type:** `void`

Registers a callback invoked when a full frame has been rendered.

callback


Function to call at the start of VBlank.

#### Parameters

| Name | Description |
|---|---|
| `callback` | Function to call at the start of VBlank. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `registers() const`

**Return type:** `const PPURegisters &`

Read-only access to the PPU registers.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `setState(const GameBoyPPUState &state)`

**Return type:** `void`

Sets the PPU state from a serializable structure.

state


The state to set.

#### Parameters

| Name | Description |
|---|---|
| `state` | The state to set. |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `getState() const`

**Return type:** `GameBoyPPUState`

Gets the current PPU state as a serializable structure.

The current PPU state.

#### Returns

The current PPU state.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `changeMode(Mode newMode)`

**Return type:** `void`

Switches PPU mode, updates STAT and fires STAT interrupts if enabled.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `renderScanline()`

**Return type:** `void`

Renders the current scanline (BG, window, then sprites).

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `renderBackgroundLine(int line)`

**Return type:** `void`

Renders the background for one line.

line


Scanline (0-143).

#### Parameters

| Name | Description |
|---|---|
| `line` | Scanline (0-143). |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `renderWindowLine(int line)`

**Return type:** `void`

Renders the window layer for one line.

line


Scanline (0-143).

#### Parameters

| Name | Description |
|---|---|
| `line` | Scanline (0-143). |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `renderSpritesLine(int line)`

**Return type:** `void`

Renders visible sprites for one line.

line


Scanline (0-143).

#### Parameters

| Name | Description |
|---|---|
| `line` | Scanline (0-143). |

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `checkLYC()`

**Return type:** `void`

Compares LY with LYC, updates the coincidence flag and STAT interrupt.

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `getColorFromPalette(uint8_t paletteReg, uint8_t colorIndex) const`

**Return type:** `uint8_t`

Maps a 2-bit color index through a palette register.

paletteReg


BGP, OBP0 or OBP1 value. 




colorIndex


Color index (0-3). 



Resulting shade (0-3).

#### Parameters

| Name | Description |
|---|---|
| `paletteReg` | BGP, OBP0 or OBP1 value. |
| `colorIndex` | Color index (0-3). |

#### Returns

Resulting shade (0-3).

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

### `readTilePixel(uint16_t tileDataAddr, int tileX, int tileY) const`

**Return type:** `uint8_t`

Decodes one pixel of a tile.

tileDataAddr


VRAM address of the tile's first byte. 




tileX


Pixel column within the tile (0-7). 




tileY


Pixel row within the tile (0-7). 



2-bit color index (0-3).

#### Parameters

| Name | Description |
|---|---|
| `tileDataAddr` | VRAM address of the tile's first byte. |
| `tileX` | Pixel column within the tile (0-7). |
| `tileY` | Pixel row within the tile (0-7). |

#### Returns

2-bit color index (0-3).

**Source:** `src/emulators/ppu/game_boy_ppu/GameBoyPPU.hh`

## Variables

### `PPURegisters regs_`

LCD registers.

### `std::array< uint8_t, 0x2000 > vram`

Video RAM (0x8000-0x9FFF).

### `std::array< uint8_t, 0xA0 > oam`

Sprite attribute table (0xFE00-0xFE9F).

### `std::array< uint8_t, SCREEN_WIDTH *SCREEN_HEIGHT > framebuffer_`

Output pixels.

### `int dotCounter_`

Dot counter within the current line (0-455).

### `std::function< void()> frameReadyCallback_`

Called when a frame is complete.

### `std::function< void()> vblankInterrupt_`

Called to request a VBlank interrupt.

### `std::function< void()> statInterrupt_`

Called to request a STAT interrupt.

---

*Automatically generated from Doxygen XML.*
