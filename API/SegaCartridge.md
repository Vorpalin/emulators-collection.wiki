# `SegaCartridge`

**Type:** class

ROM banking for the 0x0000-0xBFFF region of the Z80 address space.

The address space is split in three 16 KiB slots, each showing one 16 KiB ROM page.
Sega mapper (almost every game). Registers live at the top of RAM and are written together with it:

Address   
Effect    


0xFFFC   
bit 3: map cartridge RAM into slot 2, bit 2: RAM bank 0/1    


0xFFFD   
page shown in slot 0 (the first 1 KiB always shows page 0)    


0xFFFE   
page shown in slot 1    


0xFFFF   
page shown in slot 2   



Codemasters mapper (detected from the ROM header checksum at 0x7FE0): the page of slot 0, 1 and 2 is selected by writing to 0x0000, 0x4000 and 0x8000. The extra RAM of "Cosmic Spacehead" is not emulated.
ROMs with a 512-byte copier header are accepted; the header is dropped. Page numbers wrap around the actual ROM size.
The cartridge always exposes 32 KiB of RAM through the battery API, since the ROM format does not say whether a game saves; a front-end only has to persist it when consumeRamDirty() reports a change.

## Functions

### `hasBattery() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `batteryRam() const`

**Return type:** `const std::vector< uint8_t > &`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `loadBatteryRam(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Restores RAM; accepts 16 KiB (bank 0 only) or 32 KiB images.

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `consumeRamDirty()`

**Return type:** `bool`

True if the game changed RAM since the last call.

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `SegaCartridge()`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `load(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Loads a ROM image from memory and resets the mapper.

false (see error()) if the image is empty or too large (> 4 MiB).

#### Returns

false (see error()) if the image is empty or too large (> 4 MiB).

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `loaded() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `error() const`

**Return type:** `const std::string &`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `reset()`

**Return type:** `void`

Resets the mapper registers (cartridge RAM is kept).

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `read(uint16_t address) const`

**Return type:** `uint8_t`

Reads from 0x0000-0xBFFF.

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Writes to 0x0000-0xBFFF (cartridge RAM, Codemasters registers).

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `writeMapper(uint16_t address, uint8_t value)`

**Return type:** `void`

Handles a write to 0xFFFC-0xFFFF (Sega mapper registers).

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `mapper() const`

**Return type:** `Mapper`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `pageCount() const`

**Return type:** `std::size_t`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `page(int slot) const`

**Return type:** `std::size_t`

Page currently shown in slot 0-2 (after wrapping).

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `getState() const`

**Return type:** `const SegaCartridgeState &`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `setState(const SegaCartridgeState &s)`

**Return type:** `void`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `ramMapped() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `ramOffset(uint16_t address) const`

**Return type:** `std::size_t`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

### `detectCodemasters() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/sega_cartridge/SegaCartridge.hh`

## Variables

### `constexpr std::size_t kPageSize`

### `constexpr std::size_t kRamSize`

### `std::vector< uint8_t > rom_`

Padded to a whole number of pages.

### `std::size_t pages_`

### `Mapper mapper_`

### `SegaCartridgeState state_`

### `std::string error_`

### `bool dirty_`

## Enumerations

### `Mapper`

- `Sega`
- `Codemasters`

---

*Automatically generated from Doxygen XML.*
