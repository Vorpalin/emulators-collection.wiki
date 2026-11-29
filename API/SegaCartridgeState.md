# `SegaCartridgeState`

**Type:** struct

Serializable cartridge state (everything except the ROM data).

## Variables

### `std::array< uint8_t, 3 > bank`

16 KiB page of each slot.

### `uint8_t ramControl`

Sega mapper register 0xFFFC.

### `std::vector< uint8_t > ram`

2 x 16 KiB cartridge RAM.

---

*Automatically generated from Doxygen XML.*
