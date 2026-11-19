# `GameBoyBusState`

**Type:** struct

State of the Game Boy bus, for serialization/deserialization.

This structure holds the state of all components in the Game Boy bus for the purpose of saving and loading the emulator's state.

## Variables

### `LR35902State cpu`

### `GameBoyInterruptControllerState interrupts`

### `APUState apu`

### `GameBoyPPUState ppu`

### `GameBoyTimerState timer`

### `GameBoyControllerState joypad`

### `std::array< uint8_t, 0x2000 > wram`

### `std::array< uint8_t, 0x7F > hram`

### `uint8_t serialData`

### `uint8_t serialControl`

### `bool dmaActive`

### `uint16_t dmaSource`

### `uint16_t dmaIndex`

### `uint8_t dmaDotCounter`

### `bool dmaJustStarted`

### `bool cgbMode`

### `bool doubleSpeed`

### `bool speedSwitchArmed`

### `uint8_t svbk`

### `std::array< uint8_t, 0x6000 > wramExt`

WRAM banks 2-7.

### `uint16_t hdmaSource`

### `uint16_t hdmaDest`

### `uint8_t hdmaRemaining`

16-byte blocks left.

### `bool hdmaActive`

HBlank DMA in progress.

---

*Automatically generated from Doxygen XML.*
