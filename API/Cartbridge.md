# `Cartbridge`

**Type:** class

Holds a loaded ROM image and services CPU reads/writes into the cartridge address space, including bank-switching writes.

## Functions

### `unknown()`

Construct an empty cartridge (no ROM loaded).

**Source:** `src/emulators/Cartbridge/Cartbridge.hh`

### `unknown(std::string & filename)`

**Return type:** `void`

Load a ROM image from disk into memory.

filename


Path to the ROM file to load.

**Source:** `src/emulators/Cartbridge/Cartbridge.hh`

### `unknown()`

**Return type:** `void`

Reset cartridge state (e.g. current bank) to its default.

**Source:** `src/emulators/Cartbridge/Cartbridge.hh`

### `unknown(uint16_t address)`

**Return type:** `uint8_t`

Read a byte from the cartridge, honoring the current bank.

address


Address within the cartridge address space. 



The byte value at that address.

**Source:** `src/emulators/Cartbridge/Cartbridge.hh`

### `unknown(uint16_t address, uint8_t value)`

**Return type:** `void`

Write to the cartridge address space; used to trigger bank switching on cartridges that support it.

address


Address within the cartridge address space. 




value


Byte value written (may be ignored, depending on the bank-switching scheme).

**Source:** `src/emulators/Cartbridge/Cartbridge.hh`

## Variables

### `std::vector< uint8_t > unknown`

Raw ROM image data.

### `uint8_t unknown`

Currently selected bank, for bank-switched cartridges.

---

*Automatically generated from Doxygen XML.*
