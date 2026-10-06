# `TIAAudio`

**Type:** class

Generates the Atari 2600's two TIA audio channels as mono float samples, driven purely by the latest register values written from the emulated CPU.

## Functions

### `TIAAudio()`

Construct the audio engine with all registers and state zeroed.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `reset()`

**Return type:** `void`

Silence both channels and reset all generator state.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `setSampleRate(int hz)`

**Return type:** `void`

Set the output sample rate used by generate().

hz


Sample rate in Hz (ignored if <= 0).

#### Parameters

| Name | Description |
|---|---|
| `hz` | Sample rate in Hz (ignored if <= 0). |

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `write(uint16_t addr, uint8_t value)`

**Return type:** `void`

Handle a CPU write to a TIA audio register.

Ignores addresses outside the audio register range.


addr


Register address; only the low 6 bits are used, and only 0x15..0x1A are audio registers. 




value


Byte value written; masked to the register's valid bits.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Register address; only the low 6 bits are used, and only 0x15..0x1A are audio registers. |
| `value` | Byte value written; masked to the register's valid bits. |

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `generate(float *out, int count)`

**Return type:** `void`

Synthesize mono samples from the current register state.

out


Destination buffer for count float samples in [-1, 1]. 




count


Number of samples to generate.

#### Parameters

| Name | Description |
|---|---|
| `out` | Destination buffer for count float samples in [-1, 1]. |
| `count` | Number of samples to generate. |

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `setState(const TIAAudioState &state)`

**Return type:** `void`

Returns the current TIA audio state for serialization/debugging.

Current state of both channels and their generator state.

#### Returns

Current state of both channels and their generator state.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `getState() const`

**Return type:** `TIAAudioState`

Sets the current TIA audio state from a serialized representation.

state


The TIA audio state to restore.

#### Parameters

| Name | Description |
|---|---|
| `state` | The TIA audio state to restore. |

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `lfsr4(uint8_t &r)`

**Return type:** `bool`

Clock a 4-bit maximal-length LFSR (x^4+x^3+1); returns the new bit.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `lfsr5(uint8_t &r)`

**Return type:** `bool`

Clock a 5-bit maximal-length LFSR (x^5+x^3+1); returns the new bit.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `lfsr9(uint16_t &r)`

**Return type:** `bool`

Clock a 9-bit maximal-length LFSR (x^9+x^5+1); returns the new bit.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `pattern31(int pos)`

**Return type:** `bool`

Duty pattern for the div-31 square wave modes (18 high, 13 low).

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `tick(Channel &ch, uint8_t audc, uint8_t audf)`

**Return type:** `void`

Advance one channel's waveform generator by one tick of the ~31.4 kHz TIA audio clock, per the AUDC waveform selection.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

## Variables

### `constexpr double kTiaAudioHz`

NTSC: 3.579545 MHz colour clock / 114 = ~31.4 kHz audio clock.

### `constexpr float kAmplitude`

Peak amplitude in [0, 1] (8000 / 32767: kept quiet, as before).

### `double sampleRate_`

Active sample rate, in Hz.

### `uint8_t regs_`

Register values: 0 AUDC0, 1 AUDC1, 2 AUDF0, 3 AUDF1, 4 AUDV0, 5 AUDV1.

### `Channel ch_`

Waveform generator state per channel.

### `double clockAcc_`

Fractional TIA-clock accumulator.

### `float xPrev_`

### `float yPrev_`

High-pass filter state.

---

*Automatically generated from Doxygen XML.*
