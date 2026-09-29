# `GameBoyTimer`

**Type:** class

## Functions

### `GameBoyTimer(InterruptController *interrupts)`

**Source:** `src/emulators/Timer/GameBoyTimer/GameBoyTimer.hh`

### `GameBoyTimer()`

**Source:** `src/emulators/Timer/GameBoyTimer/GameBoyTimer.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/Timer/GameBoyTimer/GameBoyTimer.hh`

### `tick(uint8_t cycles)`

**Return type:** `void`

**Source:** `src/emulators/Timer/GameBoyTimer/GameBoyTimer.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

**Source:** `src/emulators/Timer/GameBoyTimer/GameBoyTimer.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

**Source:** `src/emulators/Timer/GameBoyTimer/GameBoyTimer.hh`

### `timerThreshold() const`

**Return type:** `uint32_t`

**Source:** `src/emulators/Timer/GameBoyTimer/GameBoyTimer.hh`

## Variables

### `uint16_t divider`

### `uint8_t timerCounter`

### `uint8_t timerModulo`

### `uint8_t timerControl`

### `uint16_t timerCycles`

### `uint32_t dividerCounter`

### `InterruptController * interrupts`

---

*Automatically generated from Doxygen XML.*
