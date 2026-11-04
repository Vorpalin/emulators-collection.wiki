# `NesController`

**Type:** class

One standard NES controller and its 8-bit shift register.

## Functions

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/controller/nes_controller/NesController.hh`

### `setButton(Button b, bool pressed)`

**Return type:** `void`

Press or release a button (host side).

**Source:** `src/emulators/controller/nes_controller/NesController.hh`

### `write(uint8_t value)`

**Return type:** `void`

Write to $4016 (bit 0 = strobe).

**Source:** `src/emulators/controller/nes_controller/NesController.hh`

### `read()`

**Return type:** `uint8_t`

Read one bit from $4016/$4017.

**Source:** `src/emulators/controller/nes_controller/NesController.hh`

## Variables

### `uint8_t buttons_`

### `uint8_t shift_`

### `bool strobe_`

## Enumerations

### `Button`

Button bit positions, in the order the console shifts them out.

- `kA`
- `kB`
- `kSelect`
- `kStart`
- `kUp`
- `kDown`
- `kLeft`
- `kRight`

---

*Automatically generated from Doxygen XML.*
