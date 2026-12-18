# `SegaPSG`

**Type:** class

Cycle-driven PSG producing interleaved stereo float samples.

The chip ticks once every 16 [CPU](#cpu) cycles (223,721 Hz on NTSC). A tone channel toggles its output each time its counter reaches zero, giving a frequency of clock / (32 * period). Channel 3 is either periodic or white noise (16-bit LFSR, taps on bits 0 and 3), clocked at one of three fixed rates or at the rate of tone channel 2. A tone period of 0 or 1 holds the output high (the "sample playback" trick used by some games, which then modulate the volume directly).

Programming (single data port, 0x7F on the SMS):- byte with bit 7 set: `1 cc t dddd` latches channel `cc` (0-2 tone, 3 noise), `t` = 1 for the attenuation register, 0 for tone/noise, and writes the low 4 bits `dddd`;
- byte with bit 7 clear: `0 - dddddd` writes the latched register (the high 6 bits of a tone period, or the low bits of the others).

The Game Gear stereo register (port 0x06) is supported through writeStereo(); on the Master System all channels stay on both sides.

---

*Automatically generated from Doxygen XML.*
