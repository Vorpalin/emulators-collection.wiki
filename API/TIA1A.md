# `TIA1A`

**Type:** class

Emulates the Atari 2600's TIA video chip. Advances one color clock at a time via tick(), accepts CPU register writes/reads, and produces a full NTSC-timed frame buffer.

## Functions

### `unknown()`

Construct the TIA and reset it to its power-up state.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown()`

**Return type:** `void`

Reset all TIA registers and internal state.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown()`

**Return type:** `void`

Advance the TIA by one color clock, updating beam position, rendering the current pixel when appropriate, and tracking frame completion.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown(uint16_t addr, uint8_t value)`

**Return type:** `void`

Handle a CPU write to a TIA register.

addr


Register address (TIA address space). 




value


Byte value written.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown(uint16_t addr)`

**Return type:** `uint8_t`

Handle a CPU read from a TIA register (e.g. collision latches, input ports).

addr


Register address (TIA address space). 



The byte value read.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown()`

**Return type:** `bool`

Whether the CPU should currently be halted, e.g. due to WSYNC.

True if the CPU is halted.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown()`

**Return type:** `bool`

Whether a full frame has finished rendering and is ready to be displayed.

True if a new frame is available in frame().

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown()`

**Return type:** `void`

Clear the frame-ready flag after the caller has consumed the frame buffer.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown()`

**Return type:** `const uint8_t *`

Access the rendered frame buffer.

Pointer to kWidth * kHeight color-index pixels.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown(int player, bool pressed)`

**Return type:** `void`

Set the fire-button state for a player's joystick input.

player


Player index (0 or 1). 




pressed


True if the fire button is currently pressed.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown(int x)`

**Return type:** `uint8_t`

Compute the color index of the pixel at horizontal position x, resolving sprite/playfield priority, and update collision bits.

x


Horizontal beam position (0..kWidth-1). 



Color index for the pixel.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown(int x)`

**Return type:** `bool`

Test whether the playfield is set at horizontal position x.

x


Horizontal beam position. 



True if the playfield bit is set at x.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown(const Player & p, int x)`

**Return type:** `bool`

Test whether a player sprite covers horizontal position x.

p


Player state to test. 




x


Horizontal beam position. 



True if the player's graphics bitmap is set at x.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown(const Missile & m, const Player & p, int x)`

**Return type:** `bool`

Test whether a missile sprite covers horizontal position x.

m


Missile state to test. 




p


Associated player, used when the missile is locked to it. 




x


Horizontal beam position. 



True if the missile is visible at x.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown(int x)`

**Return type:** `bool`

Test whether the ball sprite covers horizontal position x.

x


Horizontal beam position. 



True if the ball is visible at x.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

### `unknown()`

**Return type:** `void`

Apply the extra-clock horizontal motion (HMOVE) adjustment to all sprite position counters.

**Source:** `src/emulators/chip/TIA1A/TIA1A.hh`

## Variables

### `constexpr int unknown`

Visible pixels per scanline.

### `constexpr int unknown`

Total scanlines per frame (NTSC).

### `constexpr int unknown`

Color clocks per scanline.

### `constexpr int unknown`

Horizontal blank clocks at the start of each line.

### `Player unknown`

Player 0 and Player 1 sprite state.

### `Missile unknown`

Missile 0 and Missile 1 sprite state.

### `Ball unknown`

Ball sprite state.

### `uint8_t unknown`

### `uint8_t unknown`

### `uint8_t unknown`

### `uint8_t unknown`

Playfield graphics registers and control.

### `uint8_t unknown`

### `uint8_t unknown`

### `uint8_t unknown`

Player, playfield and background colors.

### `uint16_t unknown`

Collision latch bits, indexed by Cx.

### `bool unknown`

### `bool unknown`

### `bool unknown`

Sync/blank/CPU-halt latches.

### `bool unknown`

### `bool unknown`

HMOVE blanking flag, frame-complete flag.

### `bool unknown`

Fire-button state per player.

### `int unknown`

### `int unknown`

Current horizontal/vertical beam position.

### `std::array< uint8_t, kWidth *kHeight > unknown`

Rendered frame buffer.

## Enumerations

### `anonymous`

Bit indices into the collision latch register (cx_).


---

*Automatically generated from Doxygen XML.*
