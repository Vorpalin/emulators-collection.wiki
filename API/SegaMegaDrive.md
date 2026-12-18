# `SegaMegaDrive`

**Type:** class

Motorola 68000 + [Z80](#z80) + VDP + [YM2612](#ym2612) + PSG machine behind the [Console](#console) API.

Wiring: the 68000 runs one instruction at a time; the cycles it used (plus the stall of a DMA from memory) advance the VDP, the controller timeouts, the [YM2612](#ym2612), PSG and the [Z80](#z80) (which runs at 15/7 of the 68000 clock rate, only while it is out of reset and the 68000 does not hold its bus). The VDP raises level 6 (frame) and level 4 (line) interrupts on the 68000 and a frame interrupt on the [Z80](#z80). A frame ends when vertical blank begins.

**Keys.** 0 Right, 1 Left, 2 Up, 3 Down, 4 A, 5 B, 6 C, 7 Start, then X, Y, Z and Mode (8-11), which switch pad 1 to the six-button protocol the first time they are used. Only controller 1 is exposed.

**Picture.** RGBA, `width()` pixels per row (256 or 320), 224 or 240 lines.

**Audio.** The [YM2612](#ym2612) (FM) and the PSG, mixed at equal weight and clamped.

---

*Automatically generated from Doxygen XML.*
