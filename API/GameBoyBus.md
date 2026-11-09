# `GameBoyBus`

**Type:** class

Connects the CPU to memory and I/O and drives component timing.

The bus owns the CPU, cartridge, PPU, timer, joypad, interrupt controller, work RAM and high RAM, and routes every CPU access to the right component according to the Game Boy memory map:

Range   
Content    


0x0000-0x7FFF   
Cartridge ROM (banked)    


0x8000-0x9FFF   
Video RAM (PPU)    


0xA000-0xBFFF   
Cartridge external RAM    


0xC000-0xDFFF   
Work RAM    


0xE000-0xFDFF   
Echo of work RAM    


0xFE00-0xFE9F   
OAM (PPU)    


0xFEA0-0xFEFF   
Unusable    


0xFF00-0xFF0F   
I/O registers    


0xFF10-0xFF3F   
Audio registers    


0xFF40-0xFF4B   
PPU registers    


0xFF4C-0xFF7F   
Unused    


0xFF80-0xFFFE   
High RAM    


0xFFFF   
Interrupt Enable register

## Inheritance

- `Bus`

## Functions

### `GameBoyBus()`

Constructs the bus and all attached components.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `~GameBoyBus()`

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `loadROM(std::string &filename)`

**Return type:** `void`

Loads a ROM into the cartridge.

filename


Path to the ROM file.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM file. |

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `loadROM(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Load a ROM image from memory.

data


Pointer to the ROM bytes. 




size


Number of bytes. 



false if the cartridge rejects the image.

#### Parameters

| Name | Description |
|---|---|
| `data` | Pointer to the ROM bytes. |
| `size` | Number of bytes. |

#### Returns

false if the cartridge rejects the image.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `reset()`

**Return type:** `void`

Resets all components to their power-on state.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

Reads a byte from the memory map.

address


16-bit bus address. 



Byte at that address.

#### Parameters

| Name | Description |
|---|---|
| `address` | 16-bit bus address. |

#### Returns

Byte at that address.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Writes a byte to the memory map.

address


16-bit bus address. 




value


Byte to write.

#### Parameters

| Name | Description |
|---|---|
| `address` | 16-bit bus address. |
| `value` | Byte to write. |

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `tick()`

**Return type:** `void`

Advances the whole system (timer, PPU, DMA, ...) by one step.

Typically called once per elapsed machine cycle by the CPU.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `step()`

**Return type:** `uint32_t`

Executes one CPU instruction and advances PPU, timer and APU.

Number of T-cycles (4.194304 MHz clock) the instruction took.

#### Returns

Number of T-cycles (4.194304 MHz clock) the instruction took.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `serialOutput() const`

**Return type:** `const std::string &`

Bytes the program has sent over the serial port (SB/SC).

Every write of 0x81 (start, internal clock) to SC appends SB. Nothing is ever shifted in; test ROMs (e.g. Blargg's) use this to print their result. Capped at 64 KiB and cleared by reset().

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `getCartridge()`

**Return type:** `GameBoyCartridge &`

Gives access to the cartridge (battery RAM, header info).

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `getCartridge() const`

**Return type:** `const GameBoyCartridge &`

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `getJoypad()`

**Return type:** `GameBoyController &`

Gives access to the joypad, to feed it host input.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `getFramebuffer() const`

**Return type:** `const std::array< uint8_t, 160 *144 > &`

Returns the current 160x144 PPU framebuffer (shade per pixel).

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `consumeFrameReady()`

**Return type:** `bool`

Tells whether a new frame has been completed since the last call, and clears the flag.

true if a frame is ready to be displayed.

#### Returns

true if a frame is ready to be displayed.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `getSample()`

**Return type:** `float`

Gets the current audio sample.

The current audio sample.

#### Returns

The current audio sample.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `getStereoSample(float &left, float &right)`

**Return type:** `void`

Gets the current stereo audio sample (left/right, each in [-1, 1]).

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `setState(const GameBoyBusState &state)`

**Return type:** `void`

Set the current state of the bus from a previously saved state.

state


State to restore.

#### Parameters

| Name | Description |
|---|---|
| `state` | State to restore. |

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `getState() const`

**Return type:** `GameBoyBusState`

Get the current state of the bus for serialization/debugging.

Current state of the bus.

#### Returns

Current state of the bus.

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

### `startOamDma(uint8_t sourceHigh)`

**Return type:** `void`

Starts an OAM DMA transfer (write to 0xFF46).

sourceHigh


High byte of the source address; 160 bytes are copied from sourceHigh << 8 into OAM.

#### Parameters

| Name | Description |
|---|---|
| `sourceHigh` | High byte of the source address; 160 bytes are copied from sourceHigh << 8 into OAM. |

**Source:** `src/emulators/bus/game_boy_bus/GameBoyBus.hh`

## Variables

### `GameBoyInterruptController interrupts`

Interrupt controller (IF at 0xFF0F, IE at 0xFFFF). Public so that the CPU and peripherals can request/query interrupts.

### `LR35902 cpu`

Sharp LR35902 CPU.

### `GameBoyCartridge cartridge`

Cartridge (ROM + external RAM).

### `GameBoyPPU ppu`

Picture processing unit.

### `std::array< uint8_t, 0x2000 > wram`

Work RAM (0xC000-0xDFFF).

### `std::array< uint8_t, 0x7F > hram`

High RAM (0xFF80-0xFFFE).

### `APU apu`

Audio processing unit.

### `GameBoyTimer timer`

DIV/TIMA/TMA/TAC timer.

### `GameBoyController joypad`

Joypad register (0xFF00).

### `uint8_t serialData`

Serial transfer data (SB, 0xFF01).

### `uint8_t serialControl`

Serial transfer control (SC, 0xFF02).

### `std::string serialOutput_`

Serial bytes sent so far (diagnostics only).

### `bool dmaActive`

True while an OAM DMA transfer is running.

### `bool frameReady`

Set by the PPU when a frame is complete.

---

*Automatically generated from Doxygen XML.*
