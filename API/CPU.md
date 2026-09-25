# `CPU`

**Type:** class

Abstract interface for an emulated processor: fetch/decode/execute cycle, reset, and memory access with cycle accounting.

## Functions

### `execute()=0`

**Return type:** `uint32_t`

Execute the next instruction.

The number of cycles the executed instruction consumed.

#### Returns

The number of cycles the executed instruction consumed.

**Source:** `src/emulators/CPU/CPU.hh`

### `reset()=0`

**Return type:** `void`

Reset the CPU to its initial power-up state.

**Source:** `src/emulators/CPU/CPU.hh`

### `readMemory(uint32_t &cycles, uint16_t address)=0`

**Return type:** `uint8_t`

Read a byte from memory via the bus, accounting for elapsed cycles.

cycles


Running cycle counter, incremented by this access. 




address


Address to read from. 



The byte value at that address.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this access. |
| `address` | Address to read from. |

#### Returns

The byte value at that address.

**Source:** `src/emulators/CPU/CPU.hh`

### `writeMemory(uint32_t &cycles, uint16_t address, uint8_t value)=0`

**Return type:** `void`

Write a byte to memory via the bus, accounting for elapsed cycles.

cycles


Running cycle counter, incremented by this access. 




address


Address to write to. 




value


Byte value to write.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this access. |
| `address` | Address to write to. |
| `value` | Byte value to write. |

**Source:** `src/emulators/CPU/CPU.hh`

---

*Automatically generated from Doxygen XML.*
