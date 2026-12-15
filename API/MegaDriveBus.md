# `MegaDriveBus`

**Type:** class

The 68000 address space and, through z80Bus(), the Z80 one.

68000 range   
Device    


0x000000-0x3FFFFF   
Cartridge (ROM, battery RAM)    


0xA00000-0xA0FFFF   
Z80 RAM and YM2612 (only while the bus is held)    


0xA10000-0xA1001F   
Version register, controller ports    


0xA11100 / 0xA11200   
Z80 bus request / reset    


0xA130F1-0xA130FF   
Cartridge mapper registers    


0xC00000-0xC0001F   
VDP data, control, H/V counter, PSG    


0xE00000-0xFFFFFF   
64 KiB work RAM, mirrored   




Z80 range   
Device    


0x0000-0x3FFF   
8 KiB RAM, mirrored    


0x4000-0x5FFF   
YM2612    


0x6000   
Bank register (9 bits, written one bit at a time)    


0x7F11   
PSG    


0x8000-0xFFFF   
32 KiB window onto the 68000 address space   



Byte accesses to the 16-bit VDP ports and to Z80 memory are replicated on both halves of the word, as on the hardware. Unmapped reads return 0xFF. The TMSS is not emulated.
Controllers: three-button pads, or six-button pads (extra X, Y, Z, Mode read on the fourth TH cycle, reset after about 1.6 ms of inactivity).

---

*Automatically generated from Doxygen XML.*
