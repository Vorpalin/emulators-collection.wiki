# `MegaDriveBusState`

**Type:** struct

Serializable state of the bus (RAM, [Z80](#z80) arbitration, pad latches).

## Variables

### `std::array< uint8_t, 0x10000 > ram`

68000 work RAM.

### `std::array< uint8_t, 0x2000 > zram`

[Z80](#z80) sound RAM.

### `uint16_t z80Bank`

Bits 23-15 of the [Z80](#z80) window.

### `bool busRequested`

68000 holds the [Z80](#z80) bus.

### `bool z80Reset`

[Z80](#z80) /RESET asserted.

### `std::array< uint8_t, 3 > padData`

Data latches.

### `std::array< uint8_t, 3 > padCtrl`

Direction latches.

### `std::array< uint8_t, 3 > padPhase`

6-button TH edge counter.

### `std::array< uint32_t, 3 > padIdle`

68000 cycles since the last edge.

---

*Automatically generated from Doxygen XML.*
