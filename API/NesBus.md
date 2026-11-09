# `NesBus`

**Type:** class

CPU memory map of the NES.

Range   
Device    


$0000-$1FFF   
2 KiB RAM (mirrored)    


$2000-$3FFF   
PPU registers (mirrored every 8)    


$4000-$4017   
APU, OAM DMA, controllers    


$4020-$FFFF   
Cartridge (mapper)

## Inheritance

- `Bus`

## Functions

### `NesBus()`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `~NesBus()=default`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `NesBus(const NesBus &)=delete`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `operator=(const NesBus &)=delete`

**Return type:** `NesBus &`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `reset()`

**Return type:** `void`

Resets all components to their power-on state.

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `loadROM(std::string &filename)`

**Return type:** `void`

Load an iNES file from disk, then reset.

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `loadROM(const uint8_t *data, std::size_t size)`

**Return type:** `bool`

Load an iNES image from memory, then reset.

false if the image is invalid or its mapper is unsupported.

#### Returns

false if the image is invalid or its mapper is unsupported.

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `error() const`

**Return type:** `const std::string &`

Reason of the last failed loadROM().

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `read(uint16_t address)`

**Return type:** `uint8_t`

Read a byte from the given memory-mapped address.

address


Address to read from. 



The byte value at that address.

#### Parameters

| Name | Description |
|---|---|
| `address` | Address to read from. |

#### Returns

The byte value at that address.

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Write a byte to the given memory-mapped address.

address


Address to write to. 




value


Byte value to write.

#### Parameters

| Name | Description |
|---|---|
| `address` | Address to write to. |
| `value` | Byte value to write. |

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `tick()`

**Return type:** `void`

Same as step(); satisfies the Bus interface.

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `step()`

**Return type:** `uint32_t`

Run one CPU instruction (or interrupt entry) and advance the PPU and APU accordingly.

CPU cycles elapsed.

#### Returns

CPU cycles elapsed.

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `consumeFrameReady()`

**Return type:** `bool`

True once per completed video frame.

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `isHalted() const`

**Return type:** `bool`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `ppu()`

**Return type:** `PPU2C02 &`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `ppu() const`

**Return type:** `const PPU2C02 &`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `apu()`

**Return type:** `NesAPU &`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `pad(std::size_t i)`

**Return type:** `NesController &`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `cartridge()`

**Return type:** `NesCartridge &`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `cartridge() const`

**Return type:** `const NesCartridge &`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `setState(const NesBusState &state)`

**Return type:** `void`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `getState() const`

**Return type:** `NesBusState`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `advance(uint32_t cpuCycles)`

**Return type:** `void`

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

### `peek(uint16_t address)`

**Return type:** `uint8_t`

Side-effect free read used to look at the next opcode.

**Source:** `src/emulators/bus/nes_bus/NesBus.hh`

## Variables

### `NesCartridge cartridge_`

### `PPU2C02 ppu_`

### `NesAPU apu_`

### `std::array< NesController, 2 > pads_`

### `std::array< uint8_t, 0x800 > ram_`

### `CPU65 cpu_`

### `uint64_t cpu_cycles_`

### `uint32_t dma_stall_`

### `uint8_t open_bus_`

### `bool irq_poll_delayed_`

Last opcode was CLI/SEI/PLP.

### `bool prev_i_`

I flag before that instruction.

---

*Automatically generated from Doxygen XML.*
