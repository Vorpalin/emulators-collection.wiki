# `Mapper`

**Type:** class

Base class for all mappers.

## Functions

### `Mapper(RomData rom)`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `~Mapper()=default`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `Mapper(const Mapper &)=delete`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `operator=(const Mapper &)=delete`

**Return type:** `Mapper &`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `CpuRead(uint16_t addr)=0`

**Return type:** `uint8_t`

[CPU](#cpu) read in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `CpuWrite(uint16_t addr, uint8_t value)=0`

**Return type:** `void`

[CPU](#cpu) write in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `PpuRead(uint16_t addr)=0`

**Return type:** `uint8_t`

PPU read in $0000-$1FFF (pattern tables).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `PpuWrite(uint16_t addr, uint8_t value)=0`

**Return type:** `void`

PPU write in $0000-$1FFF (only effective with CHR-RAM).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `GetMirroring() const`

**Return type:** `NesMirroring`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `Reset()`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `OnScanline()`

**Return type:** `void`

Called by the PPU on every (filtered) rising edge of the PPU address line A12. Scanline counters such as the MMC3 one are clocked from it.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `IrqPending() const`

**Return type:** `bool`

True while the mapper asserts the [CPU](#cpu) IRQ line.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `SaveState(nlohmann::json &j) const`

**Return type:** `void`

Serialize the mutable state (PRG-RAM, CHR-RAM and bank registers).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `LoadState(const nlohmann::json &j)`

**Return type:** `void`

Restore a state produced by [SaveState()](#savestate).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `PrgRam()`

**Return type:** `std::vector< uint8_t > &`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `PrgRam() const`

**Return type:** `const std::vector< uint8_t > &`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `LoadPrgRam(const uint8_t *data, size_t size)`

**Return type:** `bool`

Restores PRG-RAM (battery save). Size must match; not flagged as dirty.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `ConsumeRamDirty()`

**Return type:** `bool`

True if the program changed PRG-RAM since the last call.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `ReadPrg(size_t offset) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `ReadChr(size_t offset) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `WriteChr(size_t offset, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `ReadPrgRam(uint16_t addr, uint8_t *out) const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `WritePrgRam(uint16_t addr, uint8_t value)`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `PrgBanks16k() const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `PrgBanks8k() const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `PrgBanks32k() const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `ChrBanks8k() const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

### `ChrBanks1k() const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper.hh`

## Variables

### `RomData rom_`

### `bool ram_dirty_`

---

*Automatically generated from Doxygen XML.*
