# `MegaDriveCartridge`

**Type:** class

Everything seen at 0x000000-0x3FFFFF of the 68000 address space.

Accepted images: raw .bin / .md, .smd files (512-byte copier header with interleaved 16 KiB blocks, detected from the 0xAA 0xBB signature) and raw dumps carrying a 512-byte copier header. ROMs are padded to a power of two with 0xFF and mirrored, up to 8 MiB.
Battery RAM. Declared by the header ("RA" at 0x1B0 and an address range). Odd-only, even-only and 16-bit lanes are supported, stored without the unused lane. With a ROM of 2 MiB or less it is always visible; larger ROMs map it with bit 0 of register 0xA130F1 (bit 1 write-protects it).
SSF2 mapper. ROMs over 4 MiB show the eight 512 KiB windows through registers 0xA130F3-0xA130FF (slot 0 is fixed).

## Functions

### `readByte(uint32_t address) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `readWord(uint32_t address) const`

**Return type:** `uint16_t`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `writeByte(uint32_t address, uint8_t value)`

**Return type:** `void`

Writes to the cartridge area (battery RAM only).

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `writeMapper(uint32_t address, uint8_t value)`

**Return type:** `void`

Writes to the mapper registers 0xA130F1-0xA130FF.

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `hasBattery() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `batteryRam() const`

**Return type:** `const std::vector< uint8_t > &`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `loadBatteryRam(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Restores battery RAM; the size must match.

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `consumeRamDirty()`

**Return type:** `bool`

True if the game changed battery RAM since the last call.

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `load(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Loads a ROM image and resets the mapper.

false (see error()) if the image is empty, too small or too big.

#### Returns

false (see error()) if the image is empty, too small or too big.

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `loaded() const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `error() const`

**Return type:** `const std::string &`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `reset()`

**Return type:** `void`

Resets the mapper registers (battery RAM is kept).

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `header() const`

**Return type:** `const MegaDriveHeader &`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `romSize() const`

**Return type:** `std::size_t`

Size in bytes of the ROM image before padding.

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `region() const`

**Return type:** `Region`

Console region chosen from the header (USA, then Japan, Europe).

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `isPAL() const`

**Return type:** `bool`

True when the chosen region uses 50 Hz timing.

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `computeChecksum() const`

**Return type:** `uint16_t`

Sum of the 16-bit words from 0x200, as the header checksum.

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `getState() const`

**Return type:** `const MegaDriveCartridgeState &`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `setState(const MegaDriveCartridgeState &s)`

**Return type:** `void`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `sramVisible(uint32_t address) const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `sramIndex(uint32_t address) const`

**Return type:** `std::size_t`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `sramLane(uint32_t address) const`

**Return type:** `bool`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

### `romByte(uint32_t address) const`

**Return type:** `uint8_t`

**Source:** `src/emulators/cartridge/megadrive_cartridge/MegaDriveCartridge.hh`

## Variables

### `constexpr std::size_t kMaxSize`

### `std::vector< uint8_t > rom_`

Padded to a power of two.

### `std::size_t romSize_`

### `bool banked_`

ROM over 4 MiB: SSF2 mapper active.

### `MegaDriveHeader header_`

### `Lane lane_`

### `MegaDriveCartridgeState state_`

### `std::string error_`

### `bool dirty_`

## Enumerations

### `Region`

- `Japan`
- `USA`
- `Europe`

### `Lane`

- `Both`
- `Odd`
- `Even`

---

*Automatically generated from Doxygen XML.*
