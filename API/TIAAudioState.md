# `TIAAudioState`

**Type:** struct

State of the TIA audio engine, for serialization/debugging.

## Variables

### `uint8_t regs`

AUDC0, AUDC1, AUDF0, AUDF1, AUDV0, AUDV1.

### `int div`

AUDF divider counters.

### `int pos31`

Position in the 31-step pattern.

### `int pos6`

Position in the 6-step pattern.

### `int sub`

Extra /3 stage for modes 14 and 15.

### `uint8_t p4`

4-bit LFSR state.

### `uint8_t p5`

5-bit LFSR state.

### `uint16_t p9`

9-bit LFSR state (white noise).

### `bool out`

Current output level of each channel.

---

*Automatically generated from Doxygen XML.*
