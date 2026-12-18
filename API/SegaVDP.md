# `SegaVDP`

**Type:** class

Scanline-rendered Sega VDP (TMS9918 derivative) running in Mode 4.

Features: 32x28 (or 32x32) tile background with per-line horizontal scroll and per-column vertical scroll locks, left-column mask, 64 sprites (8x8 / 8x16, zoom, 8 per line with overflow and collision flags), tile priority, 192/224/240-line modes, line and frame interrupts, V/H counters, NTSC and PAL timing, and the Game Gear variant (12-bit palette, 160x144 viewport).

Not emulated: the legacy TMS9918 modes 0-3 (shown as backdrop), mid-line register changes (each line is drawn once, at its end, with the registers of that moment), and the exact H counter / light-gun latch.

Output is RGB555 per pixel (0bBBBBBGGGGGRRRRR), the same layout as the Game Boy Color framebuffer. The /INT line (level-triggered, active when pending and enabled) is reported through irqLine() and the interrupt callback.

---

*Automatically generated from Doxygen XML.*
