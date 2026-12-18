# `Channel1`

**Type:** struct

State of sound Channel 1 (square wave with frequency sweep).

Channel 1 is a square/pulse wave generator identical to Channel 2, with the addition of a frequency sweep unit (NR10) that can periodically raise or lower its frequency, and optionally disable the channel if the frequency over/underflows.

## Variables

### `bool enabled`

Whether the channel is currently active (audible / contributing to the NR52 status bit). Cleared when the length counter expires, when the volume envelope decays to silence, or when the sweep overflows.

### `uint8_t nr10`

NR10 (0xFF10) - Sweep period, direction and shift amount.

### `uint8_t nr11`

NR11 (0xFF11) - Wave duty pattern (bits 6-7) and initial length timer load value (bits 0-5).

### `uint8_t nr12`

NR12 (0xFF12) - Initial envelope volume, direction and sweep pace.

### `uint8_t nr13`

NR13 (0xFF13) - Lower 8 bits of the 11-bit period/frequency value.

### `uint8_t nr14`

NR14 (0xFF14) - Trigger bit, length-enable bit, and upper 3 bits of the 11-bit period/frequency value.

### `int timer`

Frequency timer, in [APU](#apu) clock ticks, counting down to the next waveform step (duty cycle advance).

### `int duty`

Current step (0-7) within the selected duty cycle waveform.

### `int length`

Length counter, decremented by stepLength(); the channel is disabled when it reaches zero and the length counter is enabled.

### `int volume`

Current output volume (0-15) as driven by the volume envelope.

### `int envelopeTimer`

Countdown, in envelope steps, until the next volume envelope increment/decrement performed by stepVolumeEnvelope().

### `int sweepTimer`

Countdown, in sweep steps, until the next frequency update performed by stepSweep().

### `int shadowFrequency`

Working copy of the channel's frequency used by the sweep unit, separate from the NR13/NR14 value so sweep calculations don't disturb the registers directly.

### `bool sweepEnabled`

Whether the frequency sweep unit is currently active for this channel (set on trigger based on the sweep period/shift settings).

### `uint8_t output`

Last computed analog sample (DAC input, 0-15) for this channel, before panning/mixing.

---

*Automatically generated from Doxygen XML.*
