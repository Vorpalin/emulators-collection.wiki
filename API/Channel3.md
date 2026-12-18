# `Channel3`

**Type:** struct

State of sound Channel 3 (user-defined wave).

Channel 3 plays back a 32-sample, 4-bit-per-sample waveform stored in wave RAM (0xFF30-0xFF3F), looping continuously while enabled. It has a length counter like the other channels but no volume envelope; output level is instead a simple shift (mute/100%/50%/25%) selected by NR32.

## Variables

### `bool enabled`

Whether the channel is currently active (audible / contributing to the NR52 status bit).

### `uint8_t nr30`

NR30 (0xFF1A) - DAC power bit (bit 7); the channel's DAC, and so the channel itself, is silenced when this bit is clear.

### `uint8_t nr31`

NR31 (0xFF1B) - Initial length timer load value.

### `uint8_t nr32`

NR32 (0xFF1C) - Output level selector (mute, 100%, 50%, 25%).

### `uint8_t nr33`

NR33 (0xFF1D) - Lower 8 bits of the 11-bit period/frequency value.

### `uint8_t nr34`

NR34 (0xFF1E) - Trigger bit, length-enable bit, and upper 3 bits of the 11-bit period/frequency value.

### `int timer`

Frequency timer, in [APU](#apu) clock ticks, counting down to the next wave sample advance.

### `int length`

Length counter, decremented by stepLength().

### `int position`

Index (0-31) of the current sample within the wave table.

### `std::array< uint8_t, 16 > waveTable`

16-byte wave RAM (0xFF30-0xFF3F), holding 32 packed 4-bit samples (two samples per byte, high nibble first).

### `uint8_t output`

Last computed analog sample (DAC input, 0-15) for this channel, before panning/mixing.

---

*Automatically generated from Doxygen XML.*
