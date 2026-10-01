# `APU`

**Type:** class

## Functions

### `APU()`

**Source:** `src/emulators/audio/APU/APU.hh`

### `~APU()`

**Source:** `src/emulators/audio/APU/APU.hh`

### `tick(uint32_t cycles)`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `write(uint16_t addr, uint8_t data)`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `read(uint16_t addr)`

**Return type:** `uint8_t`

**Source:** `src/emulators/audio/APU/APU.hh`

### `getSample()`

**Return type:** `float`

mono mix

**Source:** `src/emulators/audio/APU/APU.hh`

### `getStereoSample(float &left, float &right)`

**Return type:** `void`

per-side mix

**Source:** `src/emulators/audio/APU/APU.hh`

### `stepFrame()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `stepLength()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `stepVolumeEnvelope()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `stepSweep()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `calculateSweepFrequency()`

**Return type:** `int`

**Source:** `src/emulators/audio/APU/APU.hh`

### `triggerChannel1()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `triggerChannel2()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `triggerChannel3()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

### `triggerChannel4()`

**Return type:** `void`

**Source:** `src/emulators/audio/APU/APU.hh`

## Variables

### `bool audioEnabled`

### `int frameStep`

### `int frameTimer`

### `struct Channel1 channel1`

### `struct Channel2 channel2`

### `struct Channel3 channel3`

### `struct Channel4 channel4`

### `uint8_t nr50`

### `uint8_t nr51`

---

*Automatically generated from Doxygen XML.*
