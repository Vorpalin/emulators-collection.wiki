# `GameBoyController`

**Type:** class

Emulates the joypad register at 0xFF00.

On real hardware the buttons are active-low and arranged in a 2x4 matrix selected through bits 4 and 5 of the register. This class exposes a clean active-high API (`setButton(Right, true)` means "pressed") and performs the inversion internally when the register is read.

A Joypad interrupt is requested on the falling edge of a button (i.e. when it goes from released to pressed) if its group is currently selected.

## Functions

### `GameBoyController(GameBoyInterruptController *interrupts)`

Constructs the controller.

- **interrupts**: Interrupt controller used to raise the Joypad interrupt. Not owned; must outlive this object.

#### Parameters

| Name | Description |
|---|---|
| `interrupts` | Interrupt controller used to raise the Joypad interrupt. Not owned; must outlive this object. |

**Source:** `src/emulators/controller/game_boy_controller/GameBoyController.hh`

### `reset()`

**Return type:** `void`

Releases all buttons and deselects both button groups.

**Source:** `src/emulators/controller/game_boy_controller/GameBoyController.hh`

### `setButton(Button button, bool pressed)`

**Return type:** `void`

Presses or releases a button.

If the button transitions from released to pressed and the group it belongs to (D-pad or actions) is currently selected through 0xFF00, a Joypad interrupt is requested.

- **button**: The button to update.

- **pressed**: `true` if pressed, `false` if released.

#### Parameters

| Name | Description |
|---|---|
| `button` | The button to update. |
| `pressed` | `true` if pressed, `false` if released. |

**Source:** `src/emulators/controller/game_boy_controller/GameBoyController.hh`

### `read() const`

**Return type:** `uint8_t`

Reads the joypad register (0xFF00).

Bits 6-7 read as 1, bits 4-5 return the current select lines, and bits 0-3 are active-low button states for the selected group(s).

**Returns:** Value of the register.

**Source:** `src/emulators/controller/game_boy_controller/GameBoyController.hh`

### `write(uint8_t value)`

**Return type:** `void`

Writes the joypad register (0xFF00).

Only bits 4 (select D-pad) and 5 (select actions) are writable; both are active-low.

- **value**: Value written by the [CPU](#cpu).

#### Parameters

| Name | Description |
|---|---|
| `value` | Value written by the [CPU](#cpu). |

**Source:** `src/emulators/controller/game_boy_controller/GameBoyController.hh`

### `setState(const GameBoyControllerState &state)`

**Return type:** `void`

Sets the controller state from a [GameBoyControllerState](#gameboycontrollerstate) object.

- **state**: The [GameBoyControllerState](#gameboycontrollerstate) to set.

#### Parameters

| Name | Description |
|---|---|
| `state` | The [GameBoyControllerState](#gameboycontrollerstate) to set. |

**Source:** `src/emulators/controller/game_boy_controller/GameBoyController.hh`

### `getState() const`

**Return type:** `GameBoyControllerState`

Gets the current controller state as a [GameBoyControllerState](#gameboycontrollerstate) object.

**Returns:** The current [GameBoyControllerState](#gameboycontrollerstate).

**Source:** `src/emulators/controller/game_boy_controller/GameBoyController.hh`

## Variables

### `GameBoyInterruptController * interrupts`

Interrupt controller (not owned).

### `uint8_t buttons`

Pressed-button bitmask: bit set = pressed; bits 0-3 D-pad, 4-7 A/B/Select/Start.

### `uint8_t selectBits`

Bits 4-5 of 0xFF00 (active-low select lines).

## Enumerations

### `Button`

Logical buttons. The value is the bit index in the internal `buttons` state (bits 0-3: D-pad, bits 4-7: action buttons).

- `Right`: D-pad right.
- `Left`: D-pad left.
- `Up`: D-pad up.
- `Down`: D-pad down.
- `A`: A button.
- `B`: B button.
- `Select`: Select button.
- `Start`: Start button.

---

*Automatically generated from Doxygen XML.*
