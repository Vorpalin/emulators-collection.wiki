# `Mapper007`

**Type:** class

AxROM: 32 KiB switchable PRG bank and one-screen mirroring selected by bit 4 of the written value. CHR is RAM.

## Inheritance

- `Mapper`

## Functions

### `CpuRead(uint16_t addr)`

**Return type:** `uint8_t`

[CPU](#cpu) read in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `CpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

[CPU](#cpu) write in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `PpuRead(uint16_t addr)`

**Return type:** `uint8_t`

PPU read in $0000-$1FFF (pattern tables).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `PpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

PPU write in $0000-$1FFF (only effective with CHR-RAM).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `GetMirroring() const`

**Return type:** `NesMirroring`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `Reset()`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `SaveState(nlohmann::json &j) const`

**Return type:** `void`

Serialize the mutable state (PRG-RAM, CHR-RAM and bank registers).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `LoadState(const nlohmann::json &j)`

**Return type:** `void`

Restore a state produced by [SaveState()](#savestate).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `Mapper(RomData rom)`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

### `Mapper(const Mapper &)=delete`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper007.hh`

## Variables

### `uint8_t reg_`

---

*Automatically generated from Doxygen XML.*
