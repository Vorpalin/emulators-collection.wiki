# `Atari2600Bus`

**Type:** class

Concrete Bus implementation for the Atari 2600: decodes CPU addresses to the cartridge, RIOT (MOS6532) or TIA (TIA1A), owns the CPU65 core, and drives per-cycle ticking of the TIA.

## Inheritance

- `Bus`

## Functions

### `Atari2600Bus()`

Construct the bus and its owned CPU/cartridge/RIOT/TIA components.

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `loadROM(std::string &filename)`

**Return type:** `void`

Load a cartridge ROM image.

filename


Path to the ROM file to load.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM file to load. |

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `loadROM(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Load a cartridge ROM image from memory.

data


Pointer to the ROM bytes. 




size


Number of bytes. 



false if the ROM is rejected by the cartridge.

#### Parameters

| Name | Description |
|---|---|
| `data` | Pointer to the ROM bytes. |
| `size` | Number of bytes. |

#### Returns

false if the ROM is rejected by the cartridge.

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `reset()`

**Return type:** `void`

Reset the CPU and all attached components to their power-up state.

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

Read a byte from the address decoded to cartridge, RIOT or TIA.

address


Full 16-bit CPU address. 



The byte value read.

#### Parameters

| Name | Description |
|---|---|
| `address` | Full 16-bit CPU address. |

#### Returns

The byte value read.

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Write a byte to the address decoded to cartridge, RIOT or TIA. TIA audio-register writes also invoke the registered audio hook.

address


Full 16-bit CPU address. 




value


Byte value to write.

#### Parameters

| Name | Description |
|---|---|
| `address` | Full 16-bit CPU address. |
| `value` | Byte value to write. |

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `tick()`

**Return type:** `void`

Advance the bus (and the TIA) by one clock cycle.

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `frame() const`

**Return type:** `const uint8_t *`

Access the TIA's current rendered frame buffer.

Pointer to the pixel data (see TIA1A::frame()).

#### Returns

Pointer to the pixel data (see TIA1A::frame()).

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `frameReady() const`

**Return type:** `bool`

Whether the TIA has completed a full frame.

True if a new frame is ready to be displayed.

#### Returns

True if a new frame is ready to be displayed.

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `clearFrameReady()`

**Return type:** `void`

Clear the TIA's frame-ready flag after the frame is consumed.

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `setInput(uint8_t swcha, uint8_t swchb, bool fire0, bool fire1)`

**Return type:** `void`

Update the RIOT's switch inputs and the TIA's fire-button state.

swcha


Value for Port A (SWCHA), e.g. joystick directions. 




swchb


Value for Port B (SWCHB), e.g. console switches. 




fire0


Fire-button state for player 0. 




fire1


Fire-button state for player 1.

#### Parameters

| Name | Description |
|---|---|
| `swcha` | Value for Port A (SWCHA), e.g. joystick directions. |
| `swchb` | Value for Port B (SWCHB), e.g. console switches. |
| `fire0` | Fire-button state for player 0. |
| `fire1` | Fire-button state for player 1. |

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `setAudioWriteHook(std::function< void(uint16_t, uint8_t)> hook)`

**Return type:** `void`

Register a callback invoked after every write to a TIA audio register (0x15..0x1A), e.g. to feed a TIAAudio instance.

hook


Callback receiving the written address and value.

#### Parameters

| Name | Description |
|---|---|
| `hook` | Callback receiving the written address and value. |

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `getState() const`

**Return type:** `Atari2600BusState`

Get the current state of the bus for serialization/debugging.

Current state of the bus.

#### Returns

Current state of the bus.

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

### `setState(const Atari2600BusState &state)`

**Return type:** `void`

Set the current state of the bus from a previously saved state.

state


State to restore.

#### Parameters

| Name | Description |
|---|---|
| `state` | State to restore. |

**Source:** `src/emulators/bus/atari2600_bus/Atari2600Bus.hh`

## Variables

### `Atari2600Cartridge cartridge`

Loaded ROM and bank-switching state.

### `MOS6532 mos6532`

RAM, I/O ports and timer.

### `TIA1A tia1a`

Video generation and CPU-halt (WSYNC) signaling.

### `CPU65 cpu`

CPU core driving the Atari 2600.

### `std::function< void(uint16_t, uint8_t)> onAudioWrite`

Optional hook fired on TIA audio-register writes.

---

*Automatically generated from Doxygen XML.*
