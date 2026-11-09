# `GameBoyCartridge`

**Type:** class

Cartridge with memory bank controller (MBC) emulation.

Holds the ROM image and external RAM, and translates CPU accesses in 0x0000-0x7FFF (ROM) and 0xA000-0xBFFF (external RAM) into accesses to the currently selected banks. Writes to the ROM area are interpreted as MBC register writes (RAM enable, bank select, mode select, RTC latch...).

## Functions

### `GameBoyCartridge()`

Constructs an empty cartridge (no ROM loaded).

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `loadROM(std::string &filename)`

**Return type:** `void`

Loads a ROM file and configures the MBC from its header.

filename


Path to the ROM file.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM file. |

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `loadROM(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Load a ROM image from memory (no file system needed).

data


Pointer to the ROM bytes. 




size


Number of bytes (must at least cover the 0x150-byte header). 



false if the image is too small to be a Game Boy ROM.

#### Parameters

| Name | Description |
|---|---|
| `data` | Pointer to the ROM bytes. |
| `size` | Number of bytes (must at least cover the 0x150-byte header). |

#### Returns

false if the image is too small to be a Game Boy ROM.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `reset()`

**Return type:** `void`

Resets all MBC registers and banks to their power-on values.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

Reads a byte from the cartridge.

address


Raw CPU/bus address (0x0000-0x7FFF for ROM, 0xA000-0xBFFF for external RAM); this class does its own offsetting. 



The byte read (0xFF for disabled/absent RAM).

#### Parameters

| Name | Description |
|---|---|
| `address` | Raw CPU/bus address (0x0000-0x7FFF for ROM, 0xA000-0xBFFF for external RAM); this class does its own offsetting. |

#### Returns

The byte read (0xFF for disabled/absent RAM).

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Writes a byte to the cartridge.

Addresses in 0x0000-0x7FFF drive the MBC registers; addresses in 0xA000-0xBFFF write external RAM (or RTC registers on MBC3).


address


Raw CPU/bus address. 




value


Value written.

#### Parameters

| Name | Description |
|---|---|
| `address` | Raw CPU/bus address. |
| `value` | Value written. |

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `getCurrentRomBank() const`

**Return type:** `int`

Returns the ROM bank currently mapped at 0x4000-0x7FFF.

Intended for debugging.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `setState(const GameBoyCartridgeState &state)`

**Return type:** `void`

Returns the external RAM bank currently mapped at 0xA000-0xBFFF.

Intended for debugging.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `getState() const`

**Return type:** `GameBoyCartridgeState`

Returns the current state of the cartridge for serialization.

A GameBoyCartridgeState object representing the current state.

#### Returns

A GameBoyCartridgeState object representing the current state.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `hasBattery() const`

**Return type:** `bool`

True if the cartridge type has a battery (RAM survives power-off).

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `batteryRam() const`

**Return type:** `const std::vector< uint8_t > &`

Battery RAM contents (raw bytes, same layout as a .sav file).

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `loadBatteryRam(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Restores battery RAM. Fails if there is no battery or the size differs.

Does not mark the RAM as modified.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `consumeRamDirty()`

**Return type:** `bool`

Returns true if the program changed external RAM since the last call.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `storeRam(size_t offset, uint8_t value)`

**Return type:** `void`

Writes one external RAM byte and tracks whether it changed.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `detectMBC()`

**Return type:** `void`

Detects MBC type, ROM size and RAM size from the header.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `currentRomBank() const`

**Return type:** `int`

Computes the ROM bank mapped at 0x4000-0x7FFF for the active MBC.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

### `currentRamBank() const`

**Return type:** `int`

Computes the external RAM bank currently mapped at 0xA000-0xBFFF.

**Source:** `src/emulators/cartridge/game_boy_cartridge/GameBoyCartridge.hh`

## Variables

### `uint8_t mbc1RomBankLow`

5-bit register, bits 0-4 of the ROM bank.

### `uint8_t mbc1BankHigh`

2-bit register: ROM bank bits 5-6, or RAM bank.

### `bool mbc1Mode1`

false = ROM banking mode, true = RAM banking mode.

### `uint8_t mbc2RomBank`

4-bit ROM bank register.

### `uint8_t mbc3RomBank`

7-bit register, full ROM bank number.

### `uint8_t mbc3RamBank`

0x00-0x03 RAM bank, or 0x08-0x0C RTC register.

### `uint8_t rtcRegs`

RTC: seconds, minutes, hours, day-low, day-high.

### `uint8_t rtcLatchedRegs`

Latched copy of rtcRegs, read by the CPU.

### `uint8_t rtcLatchState`

Tracks the 0x00 -> 0x01 latch write sequence.

### `uint16_t mbc5RomBank`

9-bit ROM bank register (0-511).

### `uint8_t mbc5RamBank`

4-bit RAM bank register.

### `std::vector< uint8_t > romData`

Whole ROM image.

### `std::vector< uint8_t > ramData`

External (battery) RAM.

### `bool hasBattery_`

Cartridge type includes a battery.

### `bool ramDirty_`

RAM changed since consumeRamDirty().

### `MBCType mbcType`

Detected MBC type.

### `int romBankCount`

Number of 0x4000 ROM banks, min 2 (bank 0 + 1).

### `int ramBankCount`

Number of 0x2000 external RAM banks.

### `bool ramEnabled`

External RAM enable flag (0x0000-0x1FFF writes).

## Enumerations

### `MBCType`

Supported memory bank controller types.

- `None`
- `MBC1`
- `MBC2`
- `MBC3`
- `MBC5`

---

*Automatically generated from Doxygen XML.*
