# `MegaDriveCartridgeState`

**Type:** struct

Serializable cartridge state (everything except the ROM data).

## Variables

### `std::vector< uint8_t > sram`

Battery RAM (compact, see sramSize()).

### `uint8_t sramControl`

Register 0xA130F1: bit 0 map, bit 1 protect.

### `std::array< uint8_t, 8 > bank`

SSF2 pages.

---

*Automatically generated from Doxygen XML.*
