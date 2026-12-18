# `Mapper004`

**Type:** class

MMC3 (TxROM): 8 KiB PRG banks, 1 KiB / 2 KiB CHR banks, software-controlled mirroring and a scanline counter that raises IRQs.

## Inheritance

- `Mapper`

## Functions

### `CpuRead(uint16_t addr)`

**Return type:** `uint8_t`

[CPU](#cpu) read in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `CpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

[CPU](#cpu) write in $4020-$FFFF.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `PpuRead(uint16_t addr)`

**Return type:** `uint8_t`

PPU read in $0000-$1FFF (pattern tables).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `PpuWrite(uint16_t addr, uint8_t value)`

**Return type:** `void`

PPU write in $0000-$1FFF (only effective with CHR-RAM).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `GetMirroring() const`

**Return type:** `NesMirroring`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `Reset()`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `OnScanline()`

**Return type:** `void`

Called by the PPU on every (filtered) rising edge of the PPU address line A12. Scanline counters such as the MMC3 one are clocked from it.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `IrqPending() const`

**Return type:** `bool`

True while the mapper asserts the [CPU](#cpu) IRQ line.

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `SaveState(nlohmann::json &j) const`

**Return type:** `void`

Serialize the mutable state (PRG-RAM, CHR-RAM and bank registers).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `LoadState(const nlohmann::json &j)`

**Return type:** `void`

Restore a state produced by [SaveState()](#savestate).

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `Mapper(RomData rom)`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `Mapper(const Mapper &)=delete`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `PrgOffset(uint16_t addr) const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

### `ChrOffset(uint16_t addr) const`

**Return type:** `size_t`

**Source:** `src/emulators/cartridge/nes_cartridge/mapper/Mapper004.hh`

## Variables

### `uint8_t bank_select_`

### `std::array< uint8_t, 8 > regs_`

R0-R7.

### `bool horizontal_`

Mirroring bit written at $A000.

### `uint8_t irq_latch_`

### `uint8_t irq_counter_`

### `bool irq_reload_`

### `bool irq_enabled_`

### `bool irq_pending_`

---

*Automatically generated from Doxygen XML.*
