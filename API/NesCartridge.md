# `NesCartridge`

**Type:** class

NES cartridge. Reads return 0 / writes are ignored while empty.

## Functions

### `NesCartridge()=default`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `load(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Parse an iNES (or NES 2.0) image and instantiate its mapper.

data


ROM bytes. 




size


Number of bytes. 



false if the image is invalid or uses an unsupported mapper; the reason is then available through error().

#### Parameters

| Name | Description |
|---|---|
| `data` | ROM bytes. |
| `size` | Number of bytes. |

#### Returns

false if the image is invalid or uses an unsupported mapper; the reason is then available through error().

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `loaded() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `error() const`

**Return type:** `const std::string &`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `cpuRead(uint16_t addr)`

**Return type:** `uint8_t`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `cpuWrite(uint16_t addr, uint8_t v)`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `ppuRead(uint16_t addr)`

**Return type:** `uint8_t`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `ppuWrite(uint16_t addr, uint8_t v)`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `getMirroring() const`

**Return type:** `NesMirroring`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `onScanline()`

**Return type:** `void`

Notify the mapper of a filtered A12 rising edge (scanline counter).

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `irqPending() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `mapperId() const`

**Return type:** `int`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `hasBattery() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `batteryRam() const`

**Return type:** `std::vector< uint8_t >`

Battery-backed PRG-RAM (empty if the cartridge has no battery).

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `loadBatteryRam(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `consumeRamDirty()`

**Return type:** `bool`

True if the program wrote to PRG-RAM since the last call.

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `saveState() const`

**Return type:** `nlohmann::json`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

### `loadState(const nlohmann::json &j)`

**Return type:** `void`

**Source:** `src/emulators/cartridge/nes_cartridge/NesCartridge.hh`

## Variables

### `std::unique_ptr< Mapper > mapper_`

### `int mapper_id_`

### `bool has_battery_`

### `std::string error_`

---

*Automatically generated from Doxygen XML.*
