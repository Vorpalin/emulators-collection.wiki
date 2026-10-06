# `GameBoyInterruptController`

**Type:** class

## Functions

### `reset()`

**Return type:** `void`

Resets the interrupt controller to its initial state.

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `request(Flag flag)`

**Return type:** `void`

Requests an interrupt by setting the corresponding flag in the IF register.

flag


The interrupt flag to request.

#### Parameters

| Name | Description |
|---|---|
| `flag` | The interrupt flag to request. |

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `readIF() const`

**Return type:** `uint8_t`

Reads the IF register.

The value of the IF register. 

The top 3 bits of the IF register are always high.

#### Returns

The value of the IF register.

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `writeIF(uint8_t value)`

**Return type:** `void`

Writes to the IF register.

value


The value to write to the IF register. 



Only the lower 5 bits of the IF register are writable; the top 3 bits are always high.

#### Parameters

| Name | Description |
|---|---|
| `value` | The value to write to the IF register. |

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `readIE() const`

**Return type:** `uint8_t`

Reads the IE register.

The value of the IE register.

#### Returns

The value of the IE register.

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `writeIE(uint8_t value)`

**Return type:** `void`

Writes to the IE register.

value


The value to write to the IE register. 



Only the lower 5 bits of the IE register are writable; the top 3 bits are always high.

#### Parameters

| Name | Description |
|---|---|
| `value` | The value to write to the IE register. |

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `pending() const`

**Return type:** `uint8_t`

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `setState(const GameBoyInterruptControllerState &state)`

**Return type:** `void`

Sets the interrupt controller state from a serializable structure.

state


The state to set.

#### Parameters

| Name | Description |
|---|---|
| `state` | The state to set. |

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

### `getState() const`

**Return type:** `GameBoyInterruptControllerState`

Gets the current interrupt controller state as a serializable structure.

The current interrupt controller state.

#### Returns

The current interrupt controller state.

**Source:** `src/emulators/interrupt_controller/game_boy_interrupt_controller/GameBoyInterruptController.hh`

## Variables

### `uint8_t ifReg`

### `uint8_t ieReg`

## Enumerations

### `Flag`

Interrupt flags.

These are the possible interrupt flags that can be requested.

- `VBlank`
- `LCDStat`
- `Timer`
- `Serial`
- `Joypad`

---

*Automatically generated from Doxygen XML.*
