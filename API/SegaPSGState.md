# `SegaPSGState`

**Type:** struct

Serializable state of the PSG.

## Variables

### `std::array< uint16_t, 3 > tonePeriod`

10-bit tone periods.

### `std::array< int, 4 > counter`

Down counters (3 tones + noise).

### `std::array< bool, 4 > flip`

Output flip-flops.

### `std::array< uint8_t, 4 > volume`

Attenuation, 15 = off.

### `uint8_t noiseControl`

Bit 2 white noise, bits 1-0 rate.

### `uint16_t lfsr`

Noise shift register.

### `uint8_t latch`

Latched register (bits 6-4 of the byte).

### `uint8_t stereo`

Game Gear stereo mask.

### `int cycleRemainder`

[CPU](#cpu) cycles not yet ticked (0-15).

### `double phase`

Ticks since the last output sample.

### `double accL`

### `double accR`

### `double accCount`

### `double hpPrevInL`

### `double hpPrevOutL`

### `double hpPrevInR`

### `double hpPrevOutR`

---

*Automatically generated from Doxygen XML.*
