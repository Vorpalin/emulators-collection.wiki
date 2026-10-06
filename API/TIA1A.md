# `TIA1A`

**Type:** class

Emulates the Atari 2600's TIA video chip. Advances one color clock at a time via tick(), accepts CPU register writes/reads, and produces a full NTSC-timed frame buffer.

## Functions

### `TIA1A()`

Construct the TIA and reset it to its power-up state.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `reset()`

**Return type:** `void`

Reset all TIA registers and internal state.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `tick()`

**Return type:** `void`

Advance the TIA by one color clock, updating beam position, rendering the current pixel when appropriate, and tracking frame completion.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `write(uint16_t addr, uint8_t value)`

**Return type:** `void`

Handle a CPU write to a TIA register.

addr


Register address (TIA address space). 




value


Byte value written.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Register address (TIA address space). |
| `value` | Byte value written. |

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `read(uint16_t addr) const`

**Return type:** `uint8_t`

Handle a CPU read from a TIA register (e.g. collision latches, input ports).

addr


Register address (TIA address space). 



The byte value read.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Register address (TIA address space). |

#### Returns

The byte value read.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `cpuHalted() const`

**Return type:** `bool`

Whether the CPU should currently be halted, e.g. due to WSYNC.

True if the CPU is halted.

#### Returns

True if the CPU is halted.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `frameReady() const`

**Return type:** `bool`

Whether a full frame has finished rendering and is ready to be displayed.

True if a new frame is available in frame().

#### Returns

True if a new frame is available in frame().

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `clearFrameReady()`

**Return type:** `void`

Clear the frame-ready flag after the caller has consumed the frame buffer.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `frame() const`

**Return type:** `const uint8_t *`

Access the rendered frame buffer.

Pointer to kWidth * kHeight color-index pixels.

#### Returns

Pointer to kWidth * kHeight color-index pixels.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `setFire(int player, bool pressed)`

**Return type:** `void`

Set the fire-button state for a player's joystick input.

player


Player index (0 or 1). 




pressed


True if the fire button is currently pressed.

#### Parameters

| Name | Description |
|---|---|
| `player` | Player index (0 or 1). |
| `pressed` | True if the fire button is currently pressed. |

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `setState(const TIA1AState &state)`

**Return type:** `void`

Get the current TIA state as a serializable structure.

The current TIA state.

#### Returns

The current TIA state.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `getState() const`

**Return type:** `TIA1AState`

Sets the TIA state from a serializable structure.

state


The state to set. 



The current TIA state.

#### Parameters

| Name | Description |
|---|---|
| `state` | The state to set. |

#### Returns

The current TIA state.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `renderPixel(int x)`

**Return type:** `uint8_t`

Compute the color index of the pixel at horizontal position x, resolving sprite/playfield priority, and update collision bits.

x


Horizontal beam position (0..kWidth-1). 



Color index for the pixel.

#### Parameters

| Name | Description |
|---|---|
| `x` | Horizontal beam position (0..kWidth-1). |

#### Returns

Color index for the pixel.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `playfieldBit(int x) const`

**Return type:** `bool`

Test whether the playfield is set at horizontal position x.

x


Horizontal beam position. 



True if the playfield bit is set at x.

#### Parameters

| Name | Description |
|---|---|
| `x` | Horizontal beam position. |

#### Returns

True if the playfield bit is set at x.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `playerPixel(const Player &p, int x) const`

**Return type:** `bool`

Test whether a player sprite covers horizontal position x.

p


Player state to test. 




x


Horizontal beam position. 



True if the player's graphics bitmap is set at x.

#### Parameters

| Name | Description |
|---|---|
| `p` | Player state to test. |
| `x` | Horizontal beam position. |

#### Returns

True if the player's graphics bitmap is set at x.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `missilePixel(const Missile &m, const Player &p, int x) const`

**Return type:** `bool`

Test whether a missile sprite covers horizontal position x.

m


Missile state to test. 




p


Associated player, used when the missile is locked to it. 




x


Horizontal beam position. 



True if the missile is visible at x.

#### Parameters

| Name | Description |
|---|---|
| `m` | Missile state to test. |
| `p` | Associated player, used when the missile is locked to it. |
| `x` | Horizontal beam position. |

#### Returns

True if the missile is visible at x.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `ballPixel(int x) const`

**Return type:** `bool`

Test whether the ball sprite covers horizontal position x.

x


Horizontal beam position. 



True if the ball is visible at x.

#### Parameters

| Name | Description |
|---|---|
| `x` | Horizontal beam position. |

#### Returns

True if the ball is visible at x.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

### `applyHmove()`

**Return type:** `void`

Apply the extra-clock horizontal motion (HMOVE) adjustment to all sprite position counters.

**Source:** `src/emulators/ppu/TIA1A/TIA1A.hh`

## Variables

### `constexpr int kWidth`

Visible pixels per scanline.

### `constexpr int kHeight`

Total scanlines per frame (NTSC).

### `constexpr int kLineClocks`

Color clocks per scanline.

### `constexpr int kHBlank`

Horizontal blank clocks at the start of each line.

### `Player p_`

Player 0 and Player 1 sprite state.

### `Missile m_`

Missile 0 and Missile 1 sprite state.

### `Ball bl_`

Ball sprite state.

### `uint8_t pf0_`

### `uint8_t pf1_`

### `uint8_t pf2_`

### `uint8_t ctrlpf_`

Playfield graphics registers and control.

### `uint8_t colup_`

### `uint8_t colupf_`

### `uint8_t colubk_`

Player, playfield and background colors.

### `uint16_t cx_`

Collision latch bits, indexed by Cx.

### `bool vsync_`

### `bool vblank_`

### `bool wsync_`

Sync/blank/CPU-halt latches.

### `bool hmoveBlank_`

### `bool frameReady_`

HMOVE blanking flag, frame-complete flag.

### `bool fire_`

Fire-button state per player.

### `int hpos_`

### `int vpos_`

Current horizontal/vertical beam position.

### `std::array< uint8_t, kWidth *kHeight > frame_`

Rendered frame buffer.

## Enumerations

### `Cx`

Bit indices into the collision latch register (cx_).

- `M0P1`
- `M0P0`
- `M1P0`
- `M1P1`
- `P0PF`
- `P0BL`
- `P1PF`
- `P1BL`
- `M0PF`
- `M0BL`
- `M1PF`
- `M1BL`
- `BLPF`
- `P0P1`
- `M0M1`

---

*Automatically generated from Doxygen XML.*
