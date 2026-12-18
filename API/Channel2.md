# `Channel2`

**Type:** struct

State of sound Channel 2 (square wave, no sweep).

Functionally identical to Channel 1 minus the frequency sweep unit.

## Variables

### `bool enabled`

Whether the channel is currently active (audible / contributing to the NR52 status bit).

### `uint8_t nr21`

NR21 (0xFF16) - Wave duty pattern (bits 6-7) and initial length timer load value (bits 0-5).

### `uint8_t nr22`

NR22 (0xFF17) - Initial envelope volume, direction and sweep pace.

### `uint8_t nr23`

NR23 (0xFF18) - Lower 8 bits of the 11-bit period/frequency value.

### `uint8_t nr24`

NR24 (0xFF19) - Trigger bit, length-enable bit, and upper 3 bits of the 11-bit period/frequency value.

### `int timer`

Frequency timer, in [APU](#apu) clock ticks, counting down to the next waveform step (duty cycle advance).

### `int duty`

Current step (0-7) within the selected duty cycle waveform.

### `int length`

Length counter, decremented by stepLength().

### `int volume`

Current output volume (0-15) as driven by the volume envelope.

### `int envelopeTimer`

Countdown, in envelope steps, until the next volume envelope increment/decrement performed by stepVolumeEnvelope().

### `uint8_t output`

Last computed analog sample (DAC input, 0-15) for this channel, before panning/mixing.

---

*Automatically generated from Doxygen XML.*
