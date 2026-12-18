# `MegaDriveVDPState`

**Type:** struct

Serializable state of the VDP (the framebuffer is redrawn every frame and is not saved).

## Variables

### `std::array< uint8_t, 0x10000 > vram`

64 KiB video RAM.

### `std::array< uint16_t, 64 > cram`

64 9-bit colours.

### `std::array< uint16_t, 40 > vsram`

40 vertical scroll words.

### `std::array< uint8_t, 32 > reg`

Registers R0-R23 (+ spare).

### `uint32_t address`

VRAM/CRAM/VSRAM address.

### `uint8_t code`

Access code (CD5-CD0).

### `bool commandPending`

First command word received.

### `bool dmaFillPending`

Fill armed, waits for data.

### `uint16_t readBuffer`

Last value read from memory.

### `bool vintPending`

Frame interrupt pending.

### `bool hintPending`

Line interrupt pending.

### `bool vintFlag`

Status bit 7.

### `bool spriteOverflow`

Status bit 6.

### `bool spriteCollision`

Status bit 5.

### `int line`

Current scanline.

### `int lineClocks`

Master clocks elapsed in the line.

### `int hintCounter`

Line counter (R10 reload).

### `int dmaBusyClocks`

Master clocks of DMA still running.

### `int z80IrqClocks`

Master clocks the [Z80](#z80) /INT stays.

### `uint32_t dmaStallClocks`

[CPU](#cpu) stall owed to the last DMA.

### `bool pal`

50 Hz timing (313 lines).

---

*Automatically generated from Doxygen XML.*
