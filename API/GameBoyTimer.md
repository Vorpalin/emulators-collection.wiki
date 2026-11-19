# `GameBoyTimer`

**Type:** class

Emulates the Game Boy Timer.

## Functions

### `GameBoyTimer(GameBoyInterruptController *interrupts)`

Construct a GameBoyTimer and reset it to its power-up state.

interrupts


Pointer to the interrupt controller.

#### Parameters

| Name | Description |
|---|---|
| `interrupts` | Pointer to the interrupt controller. |

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `GameBoyTimer()`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `reset()`

**Return type:** `void`

Reset the Game Boy Timer to its power-up state.

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `tick(uint8_t cycles)`

**Return type:** `void`

Advance the timer by the given number of CPU cycles.

cycles


Number of CPU cycles to advance the timer by.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Number of CPU cycles to advance the timer by. |

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

Read from a Game Boy Timer register.

address


The register address to read from. 



The value read.

#### Parameters

| Name | Description |
|---|---|
| `address` | The register address to read from. |

#### Returns

The value read.

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Write to a Game Boy Timer register.

address


The register address to write to. 




value


The value to write.

#### Parameters

| Name | Description |
|---|---|
| `address` | The register address to write to. |
| `value` | The value to write. |

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `setState(const GameBoyTimerState &state)`

**Return type:** `void`

Set the state of the Game Boy Timer from a serializable structure.

state


The state to set.

#### Parameters

| Name | Description |
|---|---|
| `state` | The state to set. |

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `getState() const`

**Return type:** `GameBoyTimerState`

Get the current Game Boy Timer state as a serializable structure.

The current Game Boy Timer state.

#### Returns

The current Game Boy Timer state.

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `timerInput() const`

**Return type:** `uint8_t`

Read the timer input selected by TAC and the divider.

The selected timer input signal.

#### Returns

The selected timer input signal.

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

### `incrementTIMA()`

**Return type:** `void`

**Source:** `src/emulators/timer/game_boy_timer/GameBoyTimer.hh`

## Variables

### `uint16_t divider`

Divider register (0xFF04)

### `uint8_t timerCounter`

Timer counter (0xFF05)

### `uint8_t timerModulo`

Timer modulo (0xFF06)

### `uint8_t timerControl`

Timer control (0xFF07)

### `uint16_t timerCycles`

Internal counter for timer ticks.

### `uint32_t dividerCounter`

Legacy state field; unused.

### `uint8_t reloadDelay`

Pending TIMA reload delay (0 = inactive).

### `GameBoyInterruptController * interrupts`

Handles timer interrupts.

---

*Automatically generated from Doxygen XML.*
