# `YMOperatorState`

**Type:** struct

State of one FM operator ("slot").

## Variables

### `uint32_t phase`

20-bit phase accumulator.

### `int dt`

Detune (bit 2 = sign).

### `int mul`

Frequency multiple.

### `int tl`

Total level (0.75 dB steps).

### `int ks`

Key scale.

### `int ar`

Attack rate.

### `int d1r`

First decay rate.

### `int d2r`

Second decay rate.

### `int sl`

Sustain level.

### `int rr`

Release rate.

### `bool am`

Amplitude modulation by the LFO.

### `int eg`

0 attack, 1 decay, 2 sustain, 3 release, 4 off.

### `int volume`

Envelope attenuation (0 loudest, 1023 silent).

### `bool keyOn`

---

*Automatically generated from Doxygen XML.*
