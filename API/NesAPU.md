# `NesAPU`

**Type:** class

## Functions

### `NesAPU()`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `reset()`

**Return type:** `void`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `setMemoryReader(MemoryReader reader)`

**Return type:** `void`

Memory access used by the DMC to fetch samples.

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `setSampleRate(int hz)`

**Return type:** `void`

Set the output sample rate (mono samples are produced at this rate).

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `step(uint32_t cpuCycles)`

**Return type:** `void`

Advance the [APU](#apu) by `cpuCycles` [CPU](#cpu) cycles.

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `read(uint16_t addr)`

**Return type:** `uint8_t`

Read $4015.

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `write(uint16_t addr, uint8_t value)`

**Return type:** `void`

Write $4000-$4013, $4015 or $4017.

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `irqPending() const`

**Return type:** `bool`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `samples() const`

**Return type:** `const std::vector< float > &`

Mono samples produced since the last [clearSamples()](#clearsamples).

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `clearSamples()`

**Return type:** `void`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `getState() const`

**Return type:** `NesAPUState`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `setState(const NesAPUState &s)`

**Return type:** `void`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `tickCycle()`

**Return type:** `void`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `clockQuarterFrame()`

**Return type:** `void`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `clockHalfFrame()`

**Return type:** `void`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `clockDmc()`

**Return type:** `void`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `dmcFetch()`

**Return type:** `void`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

### `mix() const`

**Return type:** `float`

**Source:** `src/emulators/audio/nes_apu/NesAPU.hh`

## Variables

### `NesAPUState state_`

### `MemoryReader read_mem_`

### `double cycles_per_sample_`

### `double hp_alpha_`

### `std::vector< float > samples_`

### `std::array< float, 31 > pulse_table_`

### `std::array< float, 203 > tnd_table_`

## Type definitions

### `std::function< uint8_t(uint16_t)> MemoryReader`

---

*Automatically generated from Doxygen XML.*
