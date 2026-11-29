# `MasterSystemBus`

**Type:** class

Memory map and I/O ports of the Sega Master System (and Game Gear).

Memory map

Range   
Device    


0x0000-0xBFFF   
Cartridge, three 16 KiB banked slots    


0xC000-0xDFFF   
8 KiB system RAM    


0xE000-0xFFFF   
Mirror of the RAM (0xFFFC-0xFFFF also hold mapper regs)   



I/O ports (decoded on the low 8 bits):

0x00-0x3F: even = memory control (0x3E), odd = I/O control (0x3F). On the Game Gear, port 0x00 reads Start and port 0x06 writes the PSG stereo mask.
0x40-0x7F: reads give the V counter (even) or H counter (odd); writes go to the PSG.
0x80-0xBF: even = VDP data, odd = VDP control (write) / status (read).
0xC0-0xFF: reads give joypad A (even, 0xDC) or joypad B (odd, 0xDD).


There is no BIOS: the machine starts in the state the BIOS leaves it in (cartridge mapped, SP = 0xDFF0, PC = 0). The VDP /INT line drives the Z80 interrupt input; the Pause button triggers an NMI.

---

*Automatically generated from Doxygen XML.*
