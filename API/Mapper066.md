# `Mapper066`

**Type:** class

GxROM: one register selecting a 32 KiB PRG bank (bits 4-5) and an 8 KiB CHR bank (bits 0-1).

## Inheritance

- `Mapper`

## Functions

### `CpuRead(uint16_t addr)`

**Return type:** `uint8_t`

[CPU](#cpu) read in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `CpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

[CPU](#cpu) write in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `PpuRead(uint16_t addr)`

**Return type:** `uint8_t`

PPU read in $0000-$1FFF (pattern tables).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `PpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

PPU write in $0000-$1FFF (only effective with CHR-RAM).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `Reset()`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `SaveState(nlohmann::json &j) const`

**Return type:** `void`

Serialize the mutable state (PRG-RAM, CHR-RAM and bank registers).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `LoadState(const nlohmann::json &j)`

**Return type:** `void`

Restore a state produced by [SaveState()](#savestate).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `Mapper(RomData rom)`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `Mapper(const Mapper &)=delete`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

### `ChrOffset(uint16_t addr) const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper066.hh`

## Variables

### `uint8_t reg_`

---

*Automatically generated from Doxygen XML.*
