# `GameBoyCartbridge`

**Type:** class

## Functions

### `GameBoyCartbridge()`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

### `loadROM(std::string &filename)`

**Return type:** `void`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

### `getCurrentRomBank() const`

**Return type:** `int`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

### `detectMBC()`

**Return type:** `void`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

### `currentRomBank() const`

**Return type:** `int`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

### `currentRamBank() const`

**Return type:** `int`

**Source:** `src/emulators/Cartbridge/GameBoyCartbridge/GameBoyCartbridge.hh`

## Variables

### `std::vector< uint8_t > romData`

### `std::vector< uint8_t > ramData`

### `MBCType mbcType`

### `int romBankCount`

### `int ramBankCount`

### `bool ramEnabled`

### `uint8_t mbc1RomBankLow`

### `uint8_t mbc1BankHigh`

### `bool mbc1Mode1`

### `uint8_t mbc2RomBank`

### `uint8_t mbc3RomBank`

### `uint8_t mbc3RamBank`

### `uint8_t rtcRegs`

### `uint8_t rtcLatchedRegs`

### `uint8_t rtcLatchState`

### `uint16_t mbc5RomBank`

### `uint8_t mbc5RamBank`

## Enumerations

### `anonymous`


---

*Automatically generated from Doxygen XML.*
