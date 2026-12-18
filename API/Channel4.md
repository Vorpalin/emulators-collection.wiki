# `Channel4`

**Type:** struct

State of sound Channel 4 (noise).

Channel 4 generates pseudo-random noise by clocking a linear feedback shift register (LFSR) at a frequency derived from NR43, with a volume envelope identical in behavior to Channels 1 and 2.

## Variables

### `bool enabled`

Whether the channel is currently active (audible / contributing to the NR52 status bit).

### `uint8_t nr41`

NR41 (0xFF20) - Initial length timer load value.

### `uint8_t nr42`

NR42 (0xFF21) - Initial envelope volume, direction and sweep pace.

### `uint8_t nr43`

NR43 (0xFF22) - Clock shift, LFSR width (7/15-bit) and divisor code, together determining the noise frequency.

### `uint8_t nr44`

NR44 (0xFF23) - Trigger bit and length-enable bit.

### `int timer`

Frequency timer, in [APU](#apu) clock ticks, counting down to the next LFSR shift.

### `int length`

Length counter, decremented by stepLength().

### `int volume`

Current output volume (0-15) as driven by the volume envelope.

### `int envelopeTimer`

Countdown, in envelope steps, until the next volume envelope increment/decrement performed by stepVolumeEnvelope().

### `uint16_t lfsr`

Linear feedback shift register state. Reset to all bits set (0x7FFF) on trigger; its lowest bit (inverted) drives the channel's output level at each timer expiry.

### `uint8_t output`

Last computed analog sample (DAC input, 0-15) for this channel, before panning/mixing.

---

*Automatically generated from Doxygen XML.*
