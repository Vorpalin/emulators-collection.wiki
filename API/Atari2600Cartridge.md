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

### `loadROM(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Load a ROM image from memory (no file system needed).

data


Pointer to the ROM bytes. 




size


Number of bytes (2K, 4K or 8K images are supported). 



false if the image is empty or larger than 8K (unsupported bank-switching scheme); the previous ROM is then kept.

#### Parameters

| Name | Description |
|---|---|
| `data` | Pointer to the ROM bytes. |
| `size` | Number of bytes (2K, 4K or 8K images are supported). |

#### Returns

false if the image is empty or larger than 8K (unsupported bank-switching scheme); the previous ROM is then kept.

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

### `setState(const Atari2600CartridgeState &state)`

**Return type:** `void`

Set the current state of the cartridge for deserialization.

state


The state to set the cartridge to.

#### Parameters

| Name | Description |
|---|---|
| `state` | The state to set the cartridge to. |

**Source:** `src/emulators/cartridge/atari2600_cartridge/Atari2600Cartridge.hh`

### `getState() const`

**Return type:** `Atari2600CartridgeState`

Get the current state of the cartridge for serialization.

The current state of the cartridge.

#### Returns

The current state of the cartridge.

**Source:** `src/emulators/cartridge/atari2600_cartridge/Atari2600Cartridge.hh`

## Variables

### `std::vector< uint8_t > romData`

Raw ROM image data.

### `uint8_t bank`

Currently selected bank, for bank-switched cartridges.

---

*Automatically generated from Doxygen XML.*
