# `Mapper001`

**Type:** class

MMC1: 5-bit serial shift register written one bit at a time ($8000-$FFFF). The 5th write commits the value into the register selected by A14-A13.

## Inheritance

- `Mapper`

## Functions

### `CpuRead(uint16_t addr)`

**Return type:** `uint8_t`

[CPU](#cpu) read in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `CpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

[CPU](#cpu) write in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `PpuRead(uint16_t addr)`

**Return type:** `uint8_t`

PPU read in $0000-$1FFF (pattern tables).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `PpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

PPU write in $0000-$1FFF (only effective with CHR-RAM).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `GetMirroring() const`

**Return type:** `NesMirroring`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `Reset()`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `SaveState(nlohmann::json &j) const`

**Return type:** `void`

Serialize the mutable state (PRG-RAM, CHR-RAM and bank registers).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `LoadState(const nlohmann::json &j)`

**Return type:** `void`

Restore a state produced by [SaveState()](#savestate).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `Mapper(RomData rom)`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `Mapper(const Mapper &)=delete`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

### `ChrOffset(uint16_t addr) const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper001.hh`

## Variables

### `uint8_t shift_`

### `uint8_t control_`

### `uint8_t chr0_`

### `uint8_t chr1_`

### `uint8_t prg_`

---

*Automatically generated from Doxygen XML.*
