# `TIAAudio`

**Type:** class

Generates the Atari 2600's two TIA audio channels in real time via an SDL2 audio callback, driven purely by the latest register values written from the emulated CPU.

## Functions

### `TIAAudio()`

Construct the audio engine (does not open the audio device; call open() for that) and zero all registers.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `~TIAAudio()`

Destroy the audio engine, closing the audio device if open.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `TIAAudio(const TIAAudio &)=delete`

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `operator=(const TIAAudio &)=delete`

**Return type:** `TIAAudio &`

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `open(int freq=44100, int bufferSamples=512)`

**Return type:** `bool`

Initialize SDL audio and open a playback device.

The device starts corked (paused); playback begins automatically on the first write() that sets a non-zero volume.


freq


Desired sample rate, in Hz. 




bufferSamples


Desired SDL audio buffer size, in samples. 



True on success, false if SDL audio init or device open failed.

#### Parameters

| Name | Description |
|---|---|
| `freq` | Desired sample rate, in Hz. |
| `bufferSamples` | Desired SDL audio buffer size, in samples. |

#### Returns

True on success, false if SDL audio init or device open failed.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `close()`

**Return type:** `void`

Close the audio device and shut down the SDL audio subsystem if this instance initialized it.

Safe to call several times, and safe after SDL_Quit(). Call it while SDL is still alive (e.g. at the end of run()) rather than relying on the destructor, which may run after the program has already shut SDL down.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `write(uint16_t addr, uint8_t value)`

**Return type:** `void`

Handle a CPU write to a TIA audio register.

Ignores addresses outside the audio register range. Automatically un-pauses the audio device the moment a channel is given a non-zero volume.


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

### `update()`

**Return type:** `void`

Per-frame housekeeping: corks the audio stream after ~0.5 s of silence (both channel volumes at zero), which also flushes any latency the audio server has accumulated. Call once per emulated frame.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `setSampleRate(int hz)`

**Return type:** `void`

Override the sample rate used for waveform generation without reopening the device (e.g. after SDL reports a different rate).

hz


New sample rate, in Hz.

#### Parameters

| Name | Description |
|---|---|
| `hz` | New sample rate, in Hz. |

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `generate(int16_t *out, int count)`

**Return type:** `void`

Synthesize audio samples from the current register state.

Called from the SDL audio thread via the SDL callback; not intended to be called directly by emulator code.


out


Destination buffer for count mono 16-bit samples. 




count


Number of samples to generate.

#### Parameters

| Name | Description |
|---|---|
| `out` | Destination buffer for count mono 16-bit samples. |
| `count` | Number of samples to generate. |

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `lfsr4(uint8_t &r)`

**Return type:** `bool`

Clock a 4-bit maximal-length LFSR (x^4+x^3+1).

r


In/out: register state. 



New output bit.

#### Parameters

| Name | Description |
|---|---|
| `r` | In/out: register state. |

#### Returns

New output bit.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `lfsr5(uint8_t &r)`

**Return type:** `bool`

Clock a 5-bit maximal-length LFSR (x^5+x^3+1).

r


In/out: register state. 



New output bit.

#### Parameters

| Name | Description |
|---|---|
| `r` | In/out: register state. |

#### Returns

New output bit.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `lfsr9(uint16_t &r)`

**Return type:** `bool`

Clock a 9-bit maximal-length LFSR (x^9+x^5+1), used for white noise.

r


In/out: register state. 



New output bit.

#### Parameters

| Name | Description |
|---|---|
| `r` | In/out: register state. |

#### Returns

New output bit.

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `pattern31(int pos)`

**Return type:** `bool`

Duty pattern for the div-31 square wave modes (18 high, 13 low).

pos


Position within the 31-step cycle. 



True while the pattern is "high".

#### Parameters

| Name | Description |
|---|---|
| `pos` | Position within the 31-step cycle. |

#### Returns

True while the pattern is "high".

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `tick(Channel &ch, uint8_t audc, uint8_t audf)`

**Return type:** `void`

Advance one channel's waveform generator by one tick of the ~31.4 kHz TIA audio clock, per the AUDC waveform selection.

ch


Channel state to update. 




audc


AUDCx register value (waveform/noise type). 




audf


AUDFx register value (frequency divider).

#### Parameters

| Name | Description |
|---|---|
| `ch` | Channel state to update. |
| `audc` | AUDCx register value (waveform/noise type). |
| `audf` | AUDFx register value (frequency divider). |

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

### `callback(void *userdata, Uint8 *stream, int len)`

**Return type:** `void`

SDL audio callback trampoline; forwards to generate().

userdata


Pointer to the owning TIAAudio instance. 




stream


Destination buffer, as raw bytes. 




len


Length of stream, in bytes.

#### Parameters

| Name | Description |
|---|---|
| `userdata` | Pointer to the owning TIAAudio instance. |
| `stream` | Destination buffer, as raw bytes. |
| `len` | Length of stream, in bytes. |

**Source:** `src/emulators/audio/TIA1A/TIAAudio.hh`

## Variables

### `constexpr double kTiaAudioHz`

NTSC: 3.579545 MHz colour clock / 114 = ~31.4 kHz audio clock.

### `constexpr float kAmplitude`

Peak amplitude, out of 32767 (kept quiet).

### `SDL_AudioDeviceID dev_`

SDL audio device handle (0 if not open).

### `bool audioInit_`

True if this instance called SDL_InitSubSystem(SDL_INIT_AUDIO).

### `bool paused_`

True while the device is corked/paused.

### `int idleFrames_`

Consecutive silent update() calls, for auto-pause.

### `double sampleRate_`

Active sample rate, in Hz.

### `std::atomic< uint8_t > regs_`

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
