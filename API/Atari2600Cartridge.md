# `Atari2600Cartridge`

**Type:** class

Holds a loaded ROM image and services CPU reads/writes into the cartridge address space, including bank-switching writes.

## Functions

### `Atari2600Cartridge()`

Construct an empty cartridge (no ROM loaded).

**Source:** `src/emulators/cartridge/atari2600_cartridge/Atari2600Cartridge.hh`

### `loadROM(std::string &filename)`

**Return type:** `void`

Load a ROM image from disk into memory.

filename


Path to the ROM file to load.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM file to load. |

**Source:** `src/emulators/cartridge/atari2600_cartridge/Atari2600Cartridge.hh`

### `reset()`

**Return type:** `void`

Reset cartridge state (e.g. current bank) to its default.

**Source:** `src/emulators/cartridge/atari2600_cartridge/Atari2600Cartridge.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

Read a byte from the cartridge, honoring the current bank.

address


Address within the cartridge address space. 



The byte value at that address.

#### Parameters

| Name | Description |
|---|---|
| `address` | Address within the cartridge address space. |

#### Returns

The byte value at that address.

**Source:** `src/emulators/cartridge/atari2600_cartridge/Atari2600Cartridge.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Write to the cartridge address space; used to trigger bank switching on cartridges that support it.

address


Address within the cartridge address space. 




value


Byte value written (may be ignored, depending on the bank-switching scheme).

#### Parameters

| Name | Description |
|---|---|
| `address` | Address within the cartridge address space. |
| `value` | Byte value written (may be ignored, depending on the bank-switching scheme). |

**Source:** `src/emulators/cartridge/atari2600_cartridge/Atari2600Cartridge.hh`

## Variables

### `std::vector< uint8_t > romData`

Raw ROM image data.

### `uint8_t bank`

Currently selected bank, for bank-switched cartridges.

---

*Automatically generated from Doxygen XML.*
