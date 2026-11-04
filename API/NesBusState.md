# `NesBusState`

**Type:** struct

Serializable state of the whole NES (everything except the ROM data).

## Variables

### `CPU65State cpu`

### `std::array< uint8_t, 0x800 > ram`

### `PPU2C02State ppu`

### `NesAPUState apu`

### `std::array< NesController, 2 > pads`

### `nlohmann::json cartridge`

### `uint64_t cpu_cycles`

### `uint32_t dma_stall`

### `uint8_t open_bus`

---

*Automatically generated from Doxygen XML.*
