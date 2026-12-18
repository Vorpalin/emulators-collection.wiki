# `SegaVDPState`

**Type:** struct

Serializable state of the VDP (the framebuffer is not saved: it is fully redrawn every frame).

## Variables

### `std::array< uint8_t, 0x4000 > vram`

16 KiB video RAM.

### `std::array< uint8_t, 64 > cram`

Colour RAM (32 bytes SMS, 64 GG).

### `std::array< uint8_t, 16 > reg`

VDP registers R0-R10 (+ spare).

### `uint16_t address`

14-bit VRAM/CRAM address.

### `uint8_t code`

Access code (0-3).

### `bool latchPending`

First control byte received.

### `uint8_t latch`

First control byte.

### `uint8_t readBuffer`

Data port read-ahead buffer.

### `uint8_t cramLatch`

Game Gear CRAM low-byte latch.

### `bool vintPending`

Frame interrupt flag (status b7).

### `bool hintPending`

Line interrupt pending.

### `bool spriteOverflow`

Status b6.

### `bool spriteCollision`

Status b5.

### `int line`

Current scanline.

### `int lineCycles`

[CPU](#cpu) cycles elapsed in the line.

### `int hintCounter`

Line counter (R10 reload).

### `uint8_t vscroll`

Vertical scroll latched at frame start.

### `bool pal`

50 Hz timing (313 lines).

### `bool gameGear`

Game Gear VDP variant.

### `bool irqLevel`

Last level driven on /INT.

---

*Automatically generated from Doxygen XML.*
