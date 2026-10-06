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

---

*Automatically generated from Doxygen XML.*
