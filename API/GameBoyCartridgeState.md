# `GameBoyCartridgeState`

**Type:** struct

Serializable state of a Game Boy cartridge.

This structure holds the state of the cartridge for the purpose of saving and loading the emulator's state.

## Variables

### `std::vector< uint8_t > romData`

### `std::vector< uint8_t > ramData`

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

---

*Automatically generated from Doxygen XML.*
