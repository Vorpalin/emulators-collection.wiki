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


0xFF00-0xFF7F   
I/O registers    


0xFF80-0xFFFE   
High RAM    


0xFFFF   
Interrupt Enable register

## Inheritance

- `Bus`

## Functions

### `GameBoyBus()`

Constructs the bus and all attached components.

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `~GameBoyBus()`

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `loadROM(std::string &filename)`

**Return type:** `void`

Loads a ROM into the cartridge.

filename


Path to the ROM file.

#### Parameters

| Name | Description |
|---|---|
| `filename` | Path to the ROM file. |

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `reset()`

**Return type:** `void`

Resets all components to their power-on state.

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `readMemory(uint16_t address)`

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

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `writeMemory(uint16_t address, uint8_t value)`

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

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `tick()`

**Return type:** `void`

Advances the whole system (timer, PPU, DMA, ...) by one step.

Typically called once per elapsed machine cycle by the CPU.

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `getPPU() const`

**Return type:** `GameBoyPPU`

Returns a copy of the PPU.

This returns by value, so a full copy (VRAM, OAM, framebuffer) is made on each call. Prefer exposing a const reference.

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `getJoypad()`

**Return type:** `GameBoyController &`

Gives access to the joypad, to feed it host input.

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `getFramebuffer() const`

**Return type:** `const std::array< uint8_t, 160 *144 > &`

Returns the current 160x144 PPU framebuffer (shade per pixel).

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `consumeFrameReady()`

**Return type:** `bool`

Tells whether a new frame has been completed since the last call, and clears the flag.

true if a frame is ready to be displayed.

#### Returns

true if a frame is ready to be displayed.

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

### `startOamDma(uint8_t sourceHigh)`

**Return type:** `void`

Starts an OAM DMA transfer (write to 0xFF46).

sourceHigh


High byte of the source address; 160 bytes are copied from sourceHigh << 8 into OAM.

#### Parameters

| Name | Description |
|---|---|
| `sourceHigh` | High byte of the source address; 160 bytes are copied from sourceHigh << 8 into OAM. |

**Source:** `src/emulators/BUS/GameBoyBus/GameBoyBus.hh`

## Variables

### `InterruptController interrupts`

Interrupt controller (IF at 0xFF0F, IE at 0xFFFF). Public so that the CPU and peripherals can request/query interrupts.

### `LR35902 cpu`

Sharp LR35902 CPU.

### `GameBoyCartbridge cartbridge`

Cartridge (ROM + external RAM).

### `GameBoyPPU ppu`

Picture processing unit.

### `std::array< uint8_t, 0x2000 > wram`

Work RAM (0xC000-0xDFFF).

### `std::array< uint8_t, 0x7F > hram`

High RAM (0xFF80-0xFFFE).

### `GameBoyTimer timer`

DIV/TIMA/TMA/TAC timer.

### `GameBoyController joypad`

Joypad register (0xFF00).

### `uint8_t serialData`

Serial transfer data (SB, 0xFF01).

### `uint8_t serialControl`

Serial transfer control (SC, 0xFF02).

### `bool dmaActive`

True while an OAM DMA transfer is running.

### `bool frameReady`

Set by the PPU when a frame is complete.

---

*Automatically generated from Doxygen XML.*
