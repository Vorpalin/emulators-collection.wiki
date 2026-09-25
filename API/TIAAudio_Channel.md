# `TIAAudio::Channel`

**Type:** struct

Per-channel waveform generator state.

## Variables

### `int div`

AUDF divider counter.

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

Current output level of this channel.

---

*Automatically generated from Doxygen XML.*
