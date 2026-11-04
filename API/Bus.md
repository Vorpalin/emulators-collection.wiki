# `Bus`

**Type:** class

Abstract interface for an emulated system bus: handles ROM loading, reset, timing ticks and memory-mapped reads/writes.

## Functions

### `~Bus()=default`

**Source:** `src/emulators/bus/Bus.hh`

### `loadROM(std::string &filename)=0`

**Return type:** `void`

Load a ROM file into the system's memory.

filename


Path to the ROM file to load.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM file to load. |

**Source:** `src/emulators/bus/Bus.hh`

### `reset()=0`

**Return type:** `void`

Reset the bus and any connected devices to their initial state.

**Source:** `src/emulators/bus/Bus.hh`

### `tick()=0`

**Return type:** `void`

Advance the bus and connected devices by one timing step.

**Source:** `src/emulators/bus/Bus.hh`

### `read(uint16_t address)=0`

**Return type:** `uint8_t`

Read a byte from the given memory-mapped address.

address


Address to read from. 



The byte value at that address.

#### Parameters

| Name | Description |
|---|---|
| `address` | Address to read from. |

#### Returns

The byte value at that address.

**Source:** `src/emulators/bus/Bus.hh`

### `write(uint16_t address, uint8_t value)=0`

**Return type:** `void`

Write a byte to the given memory-mapped address.

address


Address to write to. 




value


Byte value to write.

#### Parameters

| Name | Description |
|---|---|
| `address` | Address to write to. |
| `value` | Byte value to write. |

**Source:** `src/emulators/bus/Bus.hh`

---

*Automatically generated from Doxygen XML.*
