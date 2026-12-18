# `Z80Bus`

**Type:** class

A [Bus](#bus) that also exposes the [Z80](#z80)'s separate 16-bit I/O port space.

The [Z80](#z80) has two address spaces: memory (accessed through [Bus::read](#busread) and [Bus::write](#buswrite)) and I/O ports (IN/OUT instructions). On a real [Z80](#z80) the low byte of the port address comes from the instruction operand or register C, and the high byte from A or B depending on the instruction, so the full 16-bit address is passed to the handlers. Many systems (e.g. the Sega Master System) only decode the low 8 bits.

## Inheritance

- `Bus`

## Functions

### `readPort(uint16_t port)=0`

**Return type:** `uint8_t`

Read a byte from an I/O port.

- **port**: Full 16-bit port address as presented on the address bus.

**Returns:** The byte read.

#### Parameters

| Name | Description |
|---|---|
| `port` | Full 16-bit port address as presented on the address bus. |

**Source:** `src/emulators/cpu/Z80/Z80Bus.hh`

### `writePort(uint16_t port, uint8_t value)=0`

**Return type:** `void`

Write a byte to an I/O port.

- **port**: Full 16-bit port address as presented on the address bus.

- **value**: Byte to write.

#### Parameters

| Name | Description |
|---|---|
| `port` | Full 16-bit port address as presented on the address bus. |
| `value` | Byte to write. |

**Source:** `src/emulators/cpu/Z80/Z80Bus.hh`

---

*Automatically generated from Doxygen XML.*
