# `SegaMegaDriveState`

**Type:** struct

Serializable state of the whole machine.

## Variables

### `M68000State cpu`

### `Z80State z80`

### `MegaDriveVDPState vdp`

### `SegaPSGState psg`

### `YM2612State ym`

### `MegaDriveBusState bus`

### `MegaDriveCartridgeState cart`

### `int z80Clocks`

Master clocks not yet turned into [Z80](#z80) cycles.

### `int z80Debt`

[Z80](#z80) cycles still to run.

### `int lastLevel`

Interrupt level seen at the previous instruction.

---

*Automatically generated from Doxygen XML.*
