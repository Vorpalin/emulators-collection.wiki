# `Chip8State`

**Type:** struct

Serializable state of a CHIP-8 emulator.

This structure holds the state of the emulator for the purpose of saving and loading the emulator's state.

## Variables

### `std::array< uint8_t, 4096 > memory`

### `std::array< uint8_t, 16 > V`

### `uint16_t I`

### `uint16_t pc`

### `std::array< uint8_t, 128 *64 > gfx`

### `uint8_t draw_flag`

### `uint8_t delay_timer`

### `uint8_t sound_timer`

### `std::array< uint16_t, 16 > stack`

### `uint16_t sp`

### `std::array< uint8_t, 16 > key`

### `std::array< uint8_t, 16 > rpl`

### `int lastPressedKey`

### `bool halted`

### `bool highResolutionMode`

### `double sampleRate`

### `double sampleAcc`

### `double phase`

### `float gain`

### `int beepHoldFrames`

### `bool beepOn`

---

*Automatically generated from Doxygen XML.*
