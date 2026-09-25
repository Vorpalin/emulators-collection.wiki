# `TIAAudio`

**Type:** class

Generates the Atari 2600's two TIA audio channels in real time via an SDL2 audio callback, driven purely by the latest register values written from the emulated CPU.

## Functions

### `unknown()`

Construct the audio engine (does not open the audio device; call open() for that) and zero all registers.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown()`

Destroy the audio engine, closing the audio device if open.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(const TIAAudio &)`

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(const TIAAudio &)`

**Return type:** `TIAAudio &`

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(int freq, int bufferSamples)`

**Return type:** `bool`

Initialize SDL audio and open a playback device.

The device starts corked (paused); playback begins automatically on the first write() that sets a non-zero volume.


freq


Desired sample rate, in Hz. 




bufferSamples


Desired SDL audio buffer size, in samples. 



True on success, false if SDL audio init or device open failed.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown()`

**Return type:** `void`

Close the audio device and shut down the SDL audio subsystem if this instance initialized it.

Safe to call several times, and safe after SDL_Quit(). Call it while SDL is still alive (e.g. at the end of run()) rather than relying on the destructor, which may run after the program has already shut SDL down.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(uint16_t addr, uint8_t value)`

**Return type:** `void`

Handle a CPU write to a TIA audio register.

Ignores addresses outside the audio register range. Automatically un-pauses the audio device the moment a channel is given a non-zero volume.


addr


Register address; only the low 6 bits are used, and only 0x15..0x1A are audio registers. 




value


Byte value written; masked to the register's valid bits.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown()`

**Return type:** `void`

Per-frame housekeeping: corks the audio stream after ~0.5 s of silence (both channel volumes at zero), which also flushes any latency the audio server has accumulated. Call once per emulated frame.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(int hz)`

**Return type:** `void`

Override the sample rate used for waveform generation without reopening the device (e.g. after SDL reports a different rate).

hz


New sample rate, in Hz.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(int16_t * out, int count)`

**Return type:** `void`

Synthesize audio samples from the current register state.

Called from the SDL audio thread via the SDL callback; not intended to be called directly by emulator code.


out


Destination buffer for count mono 16-bit samples. 




count


Number of samples to generate.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(uint8_t & r)`

**Return type:** `bool`

Clock a 4-bit maximal-length LFSR (x^4+x^3+1).

r


In/out: register state. 



New output bit.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(uint8_t & r)`

**Return type:** `bool`

Clock a 5-bit maximal-length LFSR (x^5+x^3+1).

r


In/out: register state. 



New output bit.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(uint16_t & r)`

**Return type:** `bool`

Clock a 9-bit maximal-length LFSR (x^9+x^5+1), used for white noise.

r


In/out: register state. 



New output bit.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(int pos)`

**Return type:** `bool`

Duty pattern for the div-31 square wave modes (18 high, 13 low).

pos


Position within the 31-step cycle. 



True while the pattern is "high".

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(Channel & ch, uint8_t audc, uint8_t audf)`

**Return type:** `void`

Advance one channel's waveform generator by one tick of the ~31.4 kHz TIA audio clock, per the AUDC waveform selection.

ch


Channel state to update. 




audc


AUDCx register value (waveform/noise type). 




audf


AUDFx register value (frequency divider).

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

### `unknown(void * userdata, Uint8 * stream, int len)`

**Return type:** `void`

SDL audio callback trampoline; forwards to generate().

userdata


Pointer to the owning TIAAudio instance. 




stream


Destination buffer, as raw bytes. 




len


Length of stream, in bytes.

**Source:** `src/emulators/chip/TIA1A/TIAAudio.hh`

## Variables

### `constexpr double unknown`

NTSC: 3.579545 MHz colour clock / 114 = ~31.4 kHz audio clock.

### `constexpr float unknown`

Peak amplitude, out of 32767 (kept quiet).

### `SDL_AudioDeviceID unknown`

SDL audio device handle (0 if not open).

### `bool unknown`

True if this instance called SDL_InitSubSystem(SDL_INIT_AUDIO).

### `bool unknown`

True while the device is corked/paused.

### `int unknown`

Consecutive silent update() calls, for auto-pause.

### `double unknown`

Active sample rate, in Hz.

### `std::atomic< uint8_t > unknown`

Register values: 0 AUDC0, 1 AUDC1, 2 AUDF0, 3 AUDF1, 4 AUDV0, 5 AUDV1.

### `Channel unknown`

Waveform generator state per channel.

### `double unknown`

Fractional TIA-clock accumulator.

### `float unknown`

### `float unknown`

High-pass filter state.

---

*Automatically generated from Doxygen XML.*
