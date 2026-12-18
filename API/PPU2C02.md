# `PPU2C02`

**Type:** class

## Functions

### `PPU2C02(NesCartridge *cartridge)`

- **cartridge**: Cartridge providing CHR and mirroring (not owned).

#### Parameters

| Name | Description |
|---|---|
| `cartridge` | Cartridge providing CHR and mirroring (not owned). |

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `step()`

**Return type:** `void`

Advance the PPU by one dot.

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `readRegister(uint16_t addr)`

**Return type:** `uint8_t`

Read a CPU-visible register ($2000-$3FFF, mirrors included).

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `writeRegister(uint16_t addr, uint8_t value)`

**Return type:** `void`

Write a CPU-visible register ($2000-$3FFF, mirrors included).

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `oamDmaWrite(uint8_t value)`

**Return type:** `void`

One byte of an OAM DMA transfer (same effect as a write to $2004).

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `pollNmi()`

**Return type:** `bool`

True once per NMI edge; clears the pending flag.

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `consumeFrameReady()`

**Return type:** `bool`

True once per completed frame (set when vertical blanking starts).

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `frameBuffer() const`

**Return type:** `const std::array< uint16_t, kWidth *kHeight > &`

Color indices (bits 0-5) with the emphasis bits in bits 6-8.

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `getState() const`

**Return type:** `const PPU2C02State &`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `setState(const PPU2C02State &s)`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `read(uint16_t addr)`

**Return type:** `uint8_t`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `write(uint16_t addr, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `fetchPattern(uint16_t addr)`

**Return type:** `uint8_t`

Pattern table fetch made by the rendering pipeline. Tracks A12 so that mapper scanline counters (MMC3) see the filtered rising edges.

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `trackA12(uint16_t addr)`

**Return type:** `void`

Follow the A12 address line. A rising edge that comes after A12 stayed low for a while clocks the mapper (MMC3 scanline counter).

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `renderingEnabled() const`

**Return type:** `bool`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `updateNmiLine()`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `incrementX()`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `incrementY()`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `copyX()`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `copyY()`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `loadBgShifters()`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `evaluateSprites()`

**Return type:** `void`

Find the sprites that appear on the next scanline.

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `fetchSprite(int slot, bool high)`

**Return type:** `void`

Fetch one pattern byte of sprite slot `slot` (dummy tile $FF if unused).

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `renderPixel()`

**Return type:** `void`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

### `paletteIndex(uint16_t addr)`

**Return type:** `uint8_t`

**Source:** `src/emulators/ppu/PPU2C02/PPU2C02.hh`

## Variables

### `constexpr int kWidth`

### `constexpr int kHeight`

### `PPU2C02State s_`

### `NesCartridge * cart_`

### `std::array< uint16_t, kWidth *kHeight > frame_`

## Enumerations

### `Ctrl`

Bits of the PPUCTRL register.

- `kCtrlIncrement`
- `kCtrlSpritePattern`
- `kCtrlBgPattern`
- `kCtrlSprite16`
- `kCtrlNmi`

### `Mask`

Bits of the PPUMASK register.

- `kMaskGrey`
- `kMaskBgLeft`
- `kMaskSpritesLeft`
- `kMaskBg`
- `kMaskSprites`

### `Status`

Bits of the PPUSTATUS register.

- `kStatusOverflow`
- `kStatusSprite0`
- `kStatusVBlank`

---

*Automatically generated from Doxygen XML.*
