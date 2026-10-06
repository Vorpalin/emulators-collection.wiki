# `APU`

**Type:** class

Game Boy Audio Processing Unit.

Owns the state of the four sound channels and the global mixing registers (NR50/NR51/NR52), advances them in lock-step with the CPU via tick(), and exposes the current mixed audio sample(s) for playback.
Typical usage from the bus/SoC glue code: apu.tick(cyclesElapsed);
if(apu.write(address,value)){...}//foraddresses0xFF10-0xFF3F
floatmono=apu.getSample();

## Functions

### `APU()`

Constructs the APU with all channels silenced and registers at their post-reset values.

**Source:** `src/emulators/audio/APU/APU.hh`

### `~APU()`

**Source:** `src/emulators/audio/APU/APU.hh`

### `tick(uint32_t cycles)`

**Return type:** `void`

Advances the APU state machine.

cycles


Number of elapsed CPU clock cycles (T-cycles) to emulate since the previous call.



Drives each channel's frequency timer (and therefore its waveform generation / LFSR shifting), and clocks the 512 Hz frame sequencer (stepFrame()) which in turn periodically invokes stepLength(), stepVolumeEnvelope() and stepSweep() at their standard rates.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Number of elapsed CPU clock cycles (T-cycles) to emulate since the previous call. |

**Source:** `src/emulators/audio/APU/APU.hh`

### `reset()`

**Return type:** `void`

Resets all channels, the frame sequencer and the global mixing registers (NR50/NR51/NR52) to their power-on state.

**Source:** `src/emulators/audio/APU/APU.hh`

### `write(uint16_t addr, uint8_t data)`

**Return type:** `void`

Writes a value to an APU register or to wave RAM.

addr


Absolute address in the range 0xFF10-0xFF3F. 




data


Byte value to write.



Handles writes to the per-channel NRxx registers (including triggering a channel when its trigger bit is set), to NR50/NR51/NR52, and to Channel 3's wave RAM (0xFF30-0xFF3F). Writes to most audio registers are ignored while the APU is powered off (NR52 bit 7 clear), per hardware behavior.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Absolute address in the range 0xFF10-0xFF3F. |
| `data` | Byte value to write. |

**Source:** `src/emulators/audio/APU/APU.hh`

### `read(uint16_t addr)`

**Return type:** `uint8_t`

Reads the value of an APU register or wave RAM byte.

addr


Absolute address in the range 0xFF10-0xFF3F. 



The register's current value. Write-only bits read back as set (1), per hardware behavior.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Absolute address in the range 0xFF10-0xFF3F. |

#### Returns

The register's current value. Write-only bits read back as set (1), per hardware behavior.

**Source:** `src/emulators/audio/APU/APU.hh`

### `getSample()`

**Return type:** `float`

Returns the current mono-mixed audio sample.

Mixed sample of all enabled/audible channels, normalized to the [-1.0, 1.0] (or [0.0, 1.0], depending on the DAC convention used by the implementation) floating-point range. mono mix

#### Returns

Mixed sample of all enabled/audible channels, normalized to the [-1.0, 1.0] (or [0.0, 1.0], depending on the DAC convention used by the implementation) floating-point range. mono mix

**Source:** `src/emulators/audio/APU/APU.hh`

### `getStereoSample(float &left, float &right)`

**Return type:** `void`

Returns the current stereo-mixed audio sample.

left


Mixed sample for the left output, panned and scaled according to NR50/NR51. 




right


Mixed sample for the right output, panned and scaled according to NR50/NR51. per-side mix

#### Parameters

| Name | Description |
|---|---|
| `left` | Mixed sample for the left output, panned and scaled according to NR50/NR51. |
| `right` | Mixed sample for the right output, panned and scaled according to NR50/NR51. per-side mix |

**Source:** `src/emulators/audio/APU/APU.hh`

### `setState(const APUState &state)`

**Return type:** `void`

Sets the current APU state from a serialized representation.

state


The APU state to restore.

#### Parameters

| Name | Description |
|---|---|
| `state` | The APU state to restore. |

**Source:** `src/emulators/audio/APU/APU.hh`

### `getState() const`

**Return type:** `APUState`

Returns the current APU state for serialization/debugging.

Current state of all four channels and the global mixing registers.

#### Returns

Current state of all four channels and the global mixing registers.

**Source:** `src/emulators/audio/APU/APU.hh`

### `stepFrame()`

**Return type:** `void`

Advances the frame sequencer by one step, dispatching to stepLength() (steps 0, 2, 4, 6), stepSweep() (steps 2, 6) and stepVolumeEnvelope() (step 7), matching real hardware timing.

**Source:** `src/emulators/audio/APU/APU.hh`

### `stepLength()`

**Return type:** `void`

Clocks the length counter of every channel that has its length-enable bit set, disabling any channel whose counter reaches zero.

**Source:** `src/emulators/audio/APU/APU.hh`

### `stepVolumeEnvelope()`

**Return type:** `void`

Clocks the volume envelope of Channels 1, 2 and 4, incrementing or decrementing their volume according to NRx2's envelope direction and pace.

**Source:** `src/emulators/audio/APU/APU.hh`

### `stepSweep()`

**Return type:** `void`

Clocks Channel 1's frequency sweep unit, recalculating and applying its frequency and disabling the channel on overflow.

**Source:** `src/emulators/audio/APU/APU.hh`

### `calculateSweepFrequency()`

**Return type:** `int`

Computes Channel 1's next frequency from its shadow frequency and NR10's sweep shift/direction, used by stepSweep() both to check for overflow and to obtain the value written back on an actual sweep update. The newly calculated 11-bit frequency value.

#### Returns

The newly calculated 11-bit frequency value.

**Source:** `src/emulators/audio/APU/APU.hh`

### `triggerChannel1()`

**Return type:** `void`

Triggers (restarts) Channel 1: reloads its length counter if expired, resets the duty timer and envelope, loads the sweep's shadow frequency, and re-enables the channel (DAC permitting).

**Source:** `src/emulators/audio/APU/APU.hh`

### `triggerChannel2()`

**Return type:** `void`

Triggers (restarts) Channel 2, analogous to triggerChannel1() minus the sweep setup.

**Source:** `src/emulators/audio/APU/APU.hh`

### `triggerChannel3()`

**Return type:** `void`

Triggers (restarts) Channel 3: reloads its length counter if expired, resets the wave position, and re-enables the channel (DAC/NR30 permitting).

**Source:** `src/emulators/audio/APU/APU.hh`

### `triggerChannel4()`

**Return type:** `void`

Triggers (restarts) Channel 4: reloads its length counter if expired, resets the envelope and the LFSR to 0x7FFF, and re-enables the channel (DAC permitting).

**Source:** `src/emulators/audio/APU/APU.hh`

## Variables

### `bool audioEnabled`

Master audio power state (NR52 bit 7). When false, all channels are silenced and most register writes are ignored.

### `int frameStep`

Current step (0-7) of the 512 Hz frame sequencer, advanced by stepFrame(); determines which of stepLength(), stepSweep() and stepVolumeEnvelope() fire on a given frame sequencer tick.

### `int frameTimer`

Countdown, in APU clock ticks, until the next frame sequencer step.

### `struct Channel1 channel1`

State of sound Channel 1 (square wave with sweep).

### `struct Channel2 channel2`

State of sound Channel 2 (square wave).

### `struct Channel3 channel3`

State of sound Channel 3 (user-defined wave).

### `struct Channel4 channel4`

State of sound Channel 4 (noise).

### `uint8_t nr50`

NR50 (0xFF24) - Master volume for left/right output and VIN (cartridge audio input) panning.

### `uint8_t nr51`

NR51 (0xFF25) - Per-channel left/right stereo panning.

---

*Automatically generated from Doxygen XML.*
