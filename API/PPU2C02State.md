# `PPU2C02State`

**Type:** struct

Serializable PPU state.

## Variables

### `uint8_t ctrl`

### `uint8_t mask`

### `uint8_t status`

### `uint8_t oam_addr`

### `uint16_t v`

### `uint16_t t`

### `uint8_t fine_x`

### `bool w`

### `uint8_t read_buffer`

### `uint8_t io_latch`

### `int scanline`

### `int dot`

### `bool odd_frame`

### `bool nmi_line`

### `bool nmi_pending`

### `bool frame_ready`

### `uint8_t nt_byte`

### `uint8_t at_byte`

### `uint8_t pat_lo`

### `uint8_t pat_hi`

### `uint16_t bg_lo`

### `uint16_t bg_hi`

### `uint16_t at_lo`

### `uint16_t at_hi`

### `std::array< PpuSprite, 8 > sprites`

### `uint8_t sprite_count`

### `bool sprite0_in_line`

### `bool a12`

### `uint64_t a12_low_since`

### `uint64_t dot_counter`

### `std::array< uint8_t, 4096 > vram`

### `std::array< uint8_t, 32 > palette`

### `std::array< uint8_t, 256 > oam`

---

*Automatically generated from Doxygen XML.*
