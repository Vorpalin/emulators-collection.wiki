# `YMChannelState`

**Type:** struct

State of one FM channel.

## Variables

### `int fnum`

11-bit frequency number.

### `int block`

Octave (0-7).

### `int fb`

Operator 1 feedback (0-7).

### `int alg`

Algorithm (0-7).

### `bool left`

Output to the left channel.

### `bool right`

Output to the right channel.

### `int ams`

LFO amplitude modulation sensitivity.

### `int pms`

LFO phase modulation sensitivity.

### `int out1`

Previous operator 1 outputs (feedback).

### `int out2`

### `int lastOut`

Last channel output (14-bit signed).

---

*Automatically generated from Doxygen XML.*
