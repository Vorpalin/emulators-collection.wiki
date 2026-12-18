# `Z80State`

**Type:** struct

Serializable state of a [Z80](#z80) [CPU](#cpu).

Register arrays use the encoding order B, C, D, E, H, L, F, A (index 6 holds the flags, which is never a register operand).

## Variables

### `std::array< uint8_t, 8 > reg`

B C D E H L F A.

### `std::array< uint8_t, 8 > alt`

Shadow set: B' C' D' E' H' L' F' A'.

### `uint16_t IX`

### `uint16_t IY`

### `uint16_t SP`

### `uint16_t PC`

### `uint16_t WZ`

Internal MEMPTR register (affects BIT n,(HL) flags).

### `uint8_t I`

### `uint8_t R`

### `uint8_t IM`

### `bool IFF1`

### `bool IFF2`

### `bool halted`

### `bool eiDelay`

Interrupts blocked for one instruction (EI).

### `bool nmiPending`

NMI edge latched, not yet serviced.

### `bool irqLine`

Level of the /INT line.

### `uint8_t irqData`

Byte placed on the data bus on INT ack.

### `uint8_t q`

Flags if the last instruction changed them.

### `bool ldAIR`

Last instruction was LD A,I / LD A,R.

---

*Automatically generated from Doxygen XML.*
