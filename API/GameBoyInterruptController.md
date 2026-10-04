# `GameBoyInterruptController`

**Type:** class

## Functions

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `request(Flag flag)`

**Return type:** `void`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `readIF() const`

**Return type:** `uint8_t`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `writeIF(uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `readIE() const`

**Return type:** `uint8_t`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `writeIE(uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `pending() const`

**Return type:** `uint8_t`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `setState(const GameBoyInterruptControllerState &state)`

**Return type:** `void`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `getState() const`

**Return type:** `GameBoyInterruptControllerState`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

## Variables

### `uint8_t ifReg`

### `uint8_t ieReg`

## Enumerations

### `Flag`

- `VBlank`
- `LCDStat`
- `Timer`
- `Serial`
- `Joypad`

---

*Automatically generated from Doxygen XML.*
