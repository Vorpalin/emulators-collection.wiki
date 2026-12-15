# `YM2612State`

**Type:** struct

Serializable state of the chip.

## Variables

### `std::array< std::array< YMOperatorState, 4 >, 6 > op`

### `std::array< YMChannelState, 6 > ch`

### `std::array< int, 3 > fnum3`

Channel 3 per-operator frequency numbers.

### `std::array< int, 3 > block3`

... and blocks (special mode).

### `int latch`

High-bits latch of the frequency writes.

### `std::array< uint8_t, 2 > address`

Address latches (two register banks).

### `bool lfoEnable`

### `int lfoFreq`

### `int lfoCount`

### `int lfoStep`

### `int timerA`

10-bit value.

### `int timerB`

8-bit value.

### `int countA`

Running counters.

### `int countB`

### `bool runA`

### `bool runB`

### `bool enableA`

### `bool enableB`

### `bool flagA`

### `bool flagB`

### `int clocksA`

Clocks since the last timer A count.

### `int clocksB`

### `int ch3Mode`

0 normal, 1 special (3 frequencies), 2 CSM.

### `bool dacEnable`

### `int dacData`

### `int egSub`

Samples since the last envelope step (0-2).

### `uint32_t egCount`

### `int busyClocks`

### `int sampleClocks`

---

*Automatically generated from Doxygen XML.*
