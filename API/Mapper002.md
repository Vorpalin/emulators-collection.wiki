# `Mapper002`

**Type:** class

UxROM: 16 KiB switchable bank at $8000, last bank fixed at $C000. CHR is fixed at $0000-$1FFF.

## Inheritance

- `Mapper`

## Functions

### `CpuRead(uint16_t addr)`

**Return type:** `uint8_t`

[CPU](#cpu) read in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

### `CpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

[CPU](#cpu) write in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

### `PpuRead(uint16_t addr)`

**Return type:** `uint8_t`

PPU read in $0000-$1FFF (pattern tables).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

### `PpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

PPU write in $0000-$1FFF (only effective with CHR-RAM).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

### `Reset()`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

### `SaveState(nlohmann::json &j) const`

**Return type:** `void`

Serialize the mutable state (PRG-RAM, CHR-RAM and bank registers).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

### `LoadState(const nlohmann::json &j)`

**Return type:** `void`

Restore a state produced by [SaveState()](#savestate).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

### `Mapper(RomData rom)`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

### `Mapper(const Mapper &)=delete`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper002.hh`

## Variables

### `uint8_t bank_`

---

*Automatically generated from Doxygen XML.*
