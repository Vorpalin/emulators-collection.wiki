# `M68000State`

**Type:** struct

Serializable state of the 68000.

## Variables

### `std::array< uint32_t, 8 > d`

Data registers D0-D7.

### `std::array< uint32_t, 8 > a`

Address registers (a[7] = active SP).

### `uint32_t usp`

User stack pointer.

### `uint32_t ssp`

Supervisor stack pointer.

### `uint32_t pc`

Address of the next instruction.

### `uint16_t sr`

Status register.

### `bool stopped`

Halted by STOP until an interrupt.

### `bool halted`

Double bus fault: [CPU](#cpu) stopped for good.

### `int irqLevel`

Level of the /IPL lines (0-7).

---

*Automatically generated from Doxygen XML.*
