# `GameBoyBus`

**Type:** class

## Inheritance

- `Bus`

## Functions

### `GameBoyBus()`

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `~GameBoyBus()`

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `loadROM(std::string &filename)`

**Return type:** `void`

Load a ROM file into the system's memory.

filename


Path to the ROM file to load.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM file to load. |

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `reset()`

**Return type:** `void`

Reset the bus and any connected devices to their initial state.

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `readMemory(uint16_t address)`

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

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `writeMemory(uint16_t address, uint8_t value)`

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

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `tick()`

**Return type:** `void`

Advance the bus and connected devices by one timing step.

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `getPPU() const`

**Return type:** `GameBoyPPU`

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `getJoypad()`

**Return type:** `GameBoyController &`

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `getFramebuffer() const`

**Return type:** `const std::array< uint8_t, 160 *144 > &`

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `consumeFrameReady()`

**Return type:** `bool`

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `startOamDma(uint8_t sourceHigh)`

**Return type:** `void`

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

## Variables

### `InterruptController interrupts`

### `LR35902 cpu`

### `GameBoyCartbridge cartbridge`

### `GameBoyPPU ppu`

### `std::array< uint8_t, 0x2000 > wram`

### `std::array< uint8_t, 0x7F > hram`

### `GameBoyTimer timer`

### `GameBoyController joypad`

### `uint8_t serialData`

### `uint8_t serialControl`

### `bool dmaActive`

### `bool frameReady`

---

*Automatically generated from Doxygen XML.*
