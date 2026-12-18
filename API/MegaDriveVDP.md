# `MegaDriveVDP`

**Type:** class

Scanline-rendered Mega Drive VDP.

Features: planes A and B (32/64/128 cell sizes, full / 8-line / per-line horizontal scroll, full-screen / 2-cell-column vertical scroll), the window plane, sprites (80 per frame, 20 per line in H40, link list, size, flips, x = 0 masking, overflow and collision flags), tile and sprite priority, shadow / highlight mode, H32 / H40 and V28 / V30 modes, VRAM / CRAM / VSRAM access with auto-increment, 68000-to-VDP DMA, VRAM fill and VRAM copy, frame and line interrupts, status register and V/H counters, NTSC and PAL timing.

Not emulated: interlace modes, the FIFO and its write latency, mid-line register changes (each line is drawn once, at its end, with the registers of that moment), the exact H counter, and the 128 KiB VRAM mode.

Timing is driven in 68000 cycles (one master clock = 1/7 of a cycle); a line lasts 3420 master clocks. Output is RGB555 (0bBBBBBGGGGGRRRRR).

---

*Automatically generated from Doxygen XML.*
