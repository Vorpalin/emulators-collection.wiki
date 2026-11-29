# `MasterSystemBusState`

**Type:** struct

Serializable state of the whole machine (everything but the ROM).

## Variables

### `Z80State cpu`

### `std::array< uint8_t, 0x2000 > ram`

### `SegaVDPState vdp`

### `SegaPSGState psg`

### `SegaCartridgeState cartridge`

### `uint8_t memoryControl`

### `uint8_t ioControl`

### `std::array< uint8_t, 2 > pad`

### `bool start`

### `bool pause`

### `uint64_t cpuCycles`

---

*Automatically generated from Doxygen XML.*
