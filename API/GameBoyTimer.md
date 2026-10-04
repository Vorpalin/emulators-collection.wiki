# `GameBoyTimer`

**Type:** class

## Functions

### `GameBoyTimer(GameBoyInterruptController *interrupts)`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `GameBoyTimer()`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `tick(uint8_t cycles)`

**Return type:** `void`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `setState(const GameBoyTimerState &state)`

**Return type:** `void`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `getState() const`

**Return type:** `GameBoyTimerState`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `timerThreshold() const`

**Return type:** `uint32_t`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

## Variables

### `uint16_t divider`

### `uint8_t timerCounter`

### `uint8_t timerModulo`

### `uint8_t timerControl`

### `uint16_t timerCycles`

### `uint32_t dividerCounter`

### `GameBoyInterruptController * interrupts`

---

*Automatically generated from Doxygen XML.*
