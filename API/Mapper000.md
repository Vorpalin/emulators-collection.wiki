# `Mapper000`

**Type:** class

NROM: no banking. 16 KiB PRG is mirrored in $8000-$FFFF. CHR is fixed at $0000-$1FFF.

## Inheritance

- `Mapper`

## Functions

### `CpuRead(uint16_t addr)`

**Return type:** `uint8_t`

[CPU](#cpu) read in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper000.hh`

### `CpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

[CPU](#cpu) write in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper000.hh`

### `PpuRead(uint16_t addr)`

**Return type:** `uint8_t`

PPU read in $0000-$1FFF (pattern tables).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper000.hh`

### `PpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

PPU write in $0000-$1FFF (only effective with CHR-RAM).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper000.hh`

### `Mapper(RomData rom)`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper000.hh`

### `Mapper(const Mapper &)=delete`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper000.hh`

---

*Automatically generated from Doxygen XML.*
