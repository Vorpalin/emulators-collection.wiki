# `CPU65`

**Type:** class

Emulates a MOS 6502-compatible CPU: registers, status flags, addressing modes, and the full documented + illegal instruction set, driven via a Bus for all memory access.

## Inheritance

- `CPU`

## Functions

### `isb(uint16_t addr, uint32_t &cycles)`

**Return type:** `void`

ISC/ISB: increment memory then SBC.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address of the memory operand. |
| `cycles` | Running cycle counter, incremented by this access. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `slo(uint16_t addr, uint32_t &cycles)`

**Return type:** `void`

SLO: shift memory left then OR into the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address of the memory operand. |
| `cycles` | Running cycle counter, incremented by this access. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `rla(uint16_t addr, uint32_t &cycles)`

**Return type:** `void`

RLA: rotate memory left then AND into the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address of the memory operand. |
| `cycles` | Running cycle counter, incremented by this access. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `sre(uint16_t addr, uint32_t &cycles)`

**Return type:** `void`

SRE: shift memory right then EOR into the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address of the memory operand. |
| `cycles` | Running cycle counter, incremented by this access. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `rra(uint16_t addr, uint32_t &cycles)`

**Return type:** `void`

RRA: rotate memory right then ADC into the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address of the memory operand. |
| `cycles` | Running cycle counter, incremented by this access. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `ahx(uint16_t base, uint16_t addr)`

**Return type:** `void`

AHX/SHA: store (A & X & high-byte-of-address+1) to memory.

addr


High-order byte source for the unstable high-address AND. 




high


High byte of the effective address, used in the AND.

#### Parameters

| Name | Description |
|---|---|
| `addr` | High-order byte source for the unstable high-address AND. |
| `high` | High byte of the effective address, used in the AND. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `shy(uint16_t base, uint16_t addr)`

**Return type:** `void`

SHY: store (Y & high-byte-of-address+1) to memory.

addr


Effective address to write to.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address to write to. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `shx(uint16_t base, uint16_t addr)`

**Return type:** `void`

SHX: store (X & high-byte-of-address+1) to memory.

addr


Effective address to write to.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address to write to. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `tas(uint16_t base, uint16_t addr)`

**Return type:** `void`

TAS/SHS: transfer (A & X) to SP, then store (SP & high-byte+1).

addr


Effective address to write to.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address to write to. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `xaa(uint8_t value)`

**Return type:** `void`

XAA/ANE: unstable AND of A, X and an immediate value.

value


Immediate operand.

#### Parameters

| Name | Description |
|---|---|
| `value` | Immediate operand. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `dcp(uint16_t addr, uint32_t &cycles)`

**Return type:** `void`

DCP: decrement memory then compare with the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address of the memory operand. |
| `cycles` | Running cycle counter, incremented by this access. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `alr(uint8_t value)`

**Return type:** `void`

ALR/ASR: AND accumulator with immediate, then LSR the result.

value


Immediate operand.

#### Parameters

| Name | Description |
|---|---|
| `value` | Immediate operand. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `arr(uint8_t value)`

**Return type:** `void`

ARR: AND accumulator with immediate, then ROR with special flags.

value


Immediate operand.

#### Parameters

| Name | Description |
|---|---|
| `value` | Immediate operand. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `axs(uint8_t value)`

**Return type:** `void`

AXS/SBX: AND A with X, subtract immediate, store in X.

value


Immediate operand.

#### Parameters

| Name | Description |
|---|---|
| `value` | Immediate operand. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `las(uint16_t addr, uint32_t &cycles)`

**Return type:** `void`

LAS/LAR: AND memory with SP, load result into A, X and SP.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

#### Parameters

| Name | Description |
|---|---|
| `addr` | Effective address of the memory operand. |
| `cycles` | Running cycle counter, incremented by this access. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `anc(uint8_t value)`

**Return type:** `void`

ANC: AND accumulator with immediate, copy bit 7 into carry.

value


Immediate operand.

#### Parameters

| Name | Description |
|---|---|
| `value` | Immediate operand. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `CPU65(Bus *bus)`

Construct the CPU bound to a system bus.

bus


Bus used for all memory reads/writes. Not owned.

#### Parameters

| Name | Description |
|---|---|
| `bus` | Bus used for all memory reads/writes. Not owned. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `reset()`

**Return type:** `void`

Reset the CPU per the CPU interface (delegates to resetCPU()).

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `resetCPU()`

**Return type:** `void`

Reset registers, flags and the program counter (read from the reset vector) to their power-up state.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `execute()`

**Return type:** `uint32_t`

Fetch, decode and execute the next instruction.

Number of CPU cycles consumed by the instruction.

#### Returns

Number of CPU cycles consumed by the instruction.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `read(uint32_t &cycles, uint16_t address)`

**Return type:** `uint8_t`

Read a byte from memory via the bus, accounting for cycles.

cycles


Running cycle counter, incremented by this access. 




address


Address to read from. 



The byte value at that address.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this access. |
| `address` | Address to read from. |

#### Returns

The byte value at that address.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `write(uint32_t &cycles, uint16_t address, uint8_t value)`

**Return type:** `void`

Write a byte to memory via the bus, accounting for cycles.

cycles


Running cycle counter, incremented by this access. 




address


Address to write to. 




value


Byte value to write.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this access. |
| `address` | Address to write to. |
| `value` | Byte value to write. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `write(uint16_t address, uint8_t value)`

**Return type:** `void`

Write a byte to memory via the bus without cycle accounting.

address


Address to write to. 




value


Byte value to write.

#### Parameters

| Name | Description |
|---|---|
| `address` | Address to write to. |
| `value` | Byte value to write. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `setDecimalModeEnabled(bool enabled)`

**Return type:** `void`

Enable or disable BCD arithmetic when the D flag is set.

The NES CPU (Ricoh 2A03) has no decimal mode: SED/CLD still toggle the flag but ADC/SBC always work in binary. Enabled by default (Atari 2600, MOS 6507). 

enabled


True to honour the D flag, false to ignore it.

#### Parameters

| Name | Description |
|---|---|
| `enabled` | True to honour the D flag, false to ignore it. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `nmi()`

**Return type:** `uint32_t`

Service a non-maskable interrupt (vector $FFFA).

Cycles consumed (7).

#### Returns

Cycles consumed (7).

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `irq(bool ignoreMask=false)`

**Return type:** `uint32_t`

Service a maskable interrupt (vector $FFFE) if the I flag is clear.

ignoreMask


Take the interrupt even if I is set (for callers that emulate the one-instruction polling delay of CLI/SEI/PLP). 



Cycles consumed (7), or 0 if the interrupt is masked.

#### Parameters

| Name | Description |
|---|---|
| `ignoreMask` | Take the interrupt even if I is set (for callers that emulate the one-instruction polling delay of CLI/SEI/PLP). |

#### Returns

Cycles consumed (7), or 0 if the interrupt is masked.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `setState(const CPU65State &state)`

**Return type:** `void`

Set the current CPU state from a serializable structure.

state


The state to restore.

#### Parameters

| Name | Description |
|---|---|
| `state` | The state to restore. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `getState() const`

**Return type:** `CPU65State`

Get the current CPU state as a serializable structure.

The current CPU state.

#### Returns

The current CPU state.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `interrupt(uint16_t vector)`

**Return type:** `uint32_t`

Push PC and status, set I and jump through an interrupt vector.

vector


Address of the 16-bit vector ($FFFA NMI, $FFFE IRQ). 



Cycles consumed.

#### Parameters

| Name | Description |
|---|---|
| `vector` | Address of the 16-bit vector ($FFFA NMI, $FFFE IRQ). |

#### Returns

Cycles consumed.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `zeroPageAddX(uint32_t &cycles, uint16_t &address)`

**Return type:** `void`

Compute a zero-page,X address, wrapping within the zero page.

cycles


Running cycle counter, incremented by this addressing mode. 




address


In/out: base zero-page address, updated to the indexed address.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this addressing mode. |
| `address` | In/out: base zero-page address, updated to the indexed address. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `zeroPageAddY(uint32_t &cycles, uint16_t &address)`

**Return type:** `void`

Compute a zero-page,Y address, wrapping within the zero page.

cycles


Running cycle counter, incremented by this addressing mode. 




address


In/out: base zero-page address, updated to the indexed address.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this addressing mode. |
| `address` | In/out: base zero-page address, updated to the indexed address. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `fetch(uint32_t &cycles)`

**Return type:** `uint8_t`

Fetch the byte at PC and advance PC by one.

cycles


Running cycle counter, incremented by this fetch. 



The fetched byte.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this fetch. |

#### Returns

The fetched byte.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `fetch16(uint32_t &cycles)`

**Return type:** `uint16_t`

Fetch a little-endian 16-bit word at PC and advance PC by two.

cycles


Running cycle counter, incremented by this fetch. 



The fetched 16-bit value.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this fetch. |

#### Returns

The fetched 16-bit value.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `ldaSetFlags()`

**Return type:** `void`

Update Z/N flags after an LDA.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `adcSetFlags(uint8_t value, uint16_t result)`

**Return type:** `void`

Update C/V/Z/N flags after an ADC.

value


Operand added to the accumulator. 




result


Full-width result of the addition, before truncation.

#### Parameters

| Name | Description |
|---|---|
| `value` | Operand added to the accumulator. |
| `result` | Full-width result of the addition, before truncation. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `andSetFlags()`

**Return type:** `void`

Update Z/N flags after an AND.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `aslSetFlags(uint32_t &cycles)`

**Return type:** `void`

Update C/Z/N flags after an ASL.

cycles


Running cycle counter (unused for flag computation, kept for symmetry).

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter (unused for flag computation, kept for symmetry). |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `bitSetFlags(uint8_t value)`

**Return type:** `void`

Update Z/V/N flags after a BIT test.

value


Memory operand tested against the accumulator.

#### Parameters

| Name | Description |
|---|---|
| `value` | Memory operand tested against the accumulator. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `cmpSetFlags(uint8_t value)`

**Return type:** `void`

Update C/Z/N flags after a CMP.

value


Memory operand compared against the accumulator.

#### Parameters

| Name | Description |
|---|---|
| `value` | Memory operand compared against the accumulator. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `cpxSetFlags(uint8_t value)`

**Return type:** `void`

Update C/Z/N flags after a CPX.

value


Memory operand compared against X.

#### Parameters

| Name | Description |
|---|---|
| `value` | Memory operand compared against X. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `cpySetFlags(uint8_t value)`

**Return type:** `void`

Update C/Z/N flags after a CPY.

value


Memory operand compared against Y.

#### Parameters

| Name | Description |
|---|---|
| `value` | Memory operand compared against Y. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `decSetFlags(uint8_t value)`

**Return type:** `void`

Update Z/N flags after a DEC.

value


Decremented memory value.

#### Parameters

| Name | Description |
|---|---|
| `value` | Decremented memory value. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `dexSetFlags()`

**Return type:** `void`

Update Z/N flags after a DEX.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `deySetFlags()`

**Return type:** `void`

Update Z/N flags after a DEY.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `eorSetFlags()`

**Return type:** `void`

Update Z/N flags after an EOR.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `incSetFlags(uint8_t value)`

**Return type:** `void`

Update Z/N flags after an INC.

value


Incremented memory value.

#### Parameters

| Name | Description |
|---|---|
| `value` | Incremented memory value. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `inxSetFlags()`

**Return type:** `void`

Update Z/N flags after an INX.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `inySetFlags()`

**Return type:** `void`

Update Z/N flags after an INY.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `ldxSetFlags()`

**Return type:** `void`

Update Z/N flags after an LDX.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `ldySetFlags()`

**Return type:** `void`

Update Z/N flags after an LDY.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `lsrSetFlags(uint32_t &cycles)`

**Return type:** `void`

Update C/Z/N flags after an LSR.

cycles


Running cycle counter (kept for symmetry with aslSetFlags).

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter (kept for symmetry with aslSetFlags). |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `oraSetFlags()`

**Return type:** `void`

Update Z/N flags after an ORA.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `plaSetFlags()`

**Return type:** `void`

Update Z/N flags after a PLA.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `plpSetFlags(uint8_t value)`

**Return type:** `void`

Restore processor status flags after a PLP.

value


Status byte pulled from the stack.

#### Parameters

| Name | Description |
|---|---|
| `value` | Status byte pulled from the stack. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `rolSetFlags(uint32_t &cycles)`

**Return type:** `void`

Update C/Z/N flags after a ROL.

cycles


Running cycle counter (kept for symmetry).

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter (kept for symmetry). |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `rorSetFlags(uint32_t &cycles)`

**Return type:** `void`

Update C/Z/N flags after a ROR.

cycles


Running cycle counter (kept for symmetry).

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter (kept for symmetry). |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `rtiSetFlags(uint32_t &cycles)`

**Return type:** `void`

Restore flags and PC after an RTI.

cycles


Running cycle counter, incremented by the stack pulls.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by the stack pulls. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `sbcSetFlags(uint8_t oldA, uint8_t value, uint16_t result)`

**Return type:** `void`

Update C/V/Z/N flags after an SBC.

oldA


Accumulator value before the subtraction. 




value


Operand subtracted from the accumulator. 




result


Full-width result of the subtraction, before truncation.

#### Parameters

| Name | Description |
|---|---|
| `oldA` | Accumulator value before the subtraction. |
| `value` | Operand subtracted from the accumulator. |
| `result` | Full-width result of the subtraction, before truncation. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `taxSetFlags()`

**Return type:** `void`

Update Z/N flags after a TAX.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `taySetFlags()`

**Return type:** `void`

Update Z/N flags after a TAY.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `tsxSetFlags()`

**Return type:** `void`

Update Z/N flags after a TSX.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `txaSetFlags()`

**Return type:** `void`

Update Z/N flags after a TXA.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `tyaSetFlags()`

**Return type:** `void`

Update Z/N flags after a TYA.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `push(uint32_t &cycles, uint8_t v)`

**Return type:** `void`

Push a byte onto the stack and decrement SP.

cycles


Running cycle counter, incremented by this access. 




v


Byte value to push.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this access. |
| `v` | Byte value to push. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `pull(uint32_t &cycles)`

**Return type:** `uint8_t`

Increment SP and pull a byte from the stack.

cycles


Running cycle counter, incremented by this access. 



The pulled byte.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented by this access. |

#### Returns

The pulled byte.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `asl(uint8_t v)`

**Return type:** `uint8_t`

Arithmetic shift left, updating carry from the vacated bit.

v


Value to shift. 



Shifted value.

#### Parameters

| Name | Description |
|---|---|
| `v` | Value to shift. |

#### Returns

Shifted value.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `lsr(uint8_t v)`

**Return type:** `uint8_t`

Logical shift right, updating carry from the vacated bit.

v


Value to shift. 



Shifted value.

#### Parameters

| Name | Description |
|---|---|
| `v` | Value to shift. |

#### Returns

Shifted value.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `rol(uint8_t v)`

**Return type:** `uint8_t`

Rotate left through carry.

v


Value to rotate. 



Rotated value.

#### Parameters

| Name | Description |
|---|---|
| `v` | Value to rotate. |

#### Returns

Rotated value.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `ror(uint8_t v)`

**Return type:** `uint8_t`

Rotate right through carry.

v


Value to rotate. 



Rotated value.

#### Parameters

| Name | Description |
|---|---|
| `v` | Value to rotate. |

#### Returns

Rotated value.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `adc(uint8_t v)`

**Return type:** `void`

Add with carry into the accumulator, updating flags.

v


Operand to add.

#### Parameters

| Name | Description |
|---|---|
| `v` | Operand to add. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `sbc(uint8_t v)`

**Return type:** `void`

Subtract with carry (borrow) from the accumulator, updating flags.

v


Operand to subtract.

#### Parameters

| Name | Description |
|---|---|
| `v` | Operand to subtract. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `absIndexed(uint32_t &cycles, uint8_t idx, bool write)`

**Return type:** `uint16_t`

Resolve an absolute,X or absolute,Y indexed address, adding the extra page-crossing cycle when the access is a read.

cycles


Running cycle counter, incremented as needed. 




idx


Index register value (X or Y) to add to the base address. 




write


True if this address is for a write (no penalty-cycle skip). 



The resolved effective address.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented as needed. |
| `idx` | Index register value (X or Y) to add to the base address. |
| `write` | True if this address is for a write (no penalty-cycle skip). |

#### Returns

The resolved effective address.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `branch(uint32_t &cycles, bool cond)`

**Return type:** `void`

Perform a relative branch if cond is true, consuming extra cycles when the branch is taken and/or crosses a page.

cycles


Running cycle counter, incremented as needed. 




cond


Condition controlling whether the branch is taken.

#### Parameters

| Name | Description |
|---|---|
| `cycles` | Running cycle counter, incremented as needed. |
| `cond` | Condition controlling whether the branch is taken. |

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

### `getStatus(bool breakFlag) const`

**Return type:** `uint8_t`

Build the processor status byte from the individual flags.

breakFlag


Value to encode in the Break bit (differs for BRK/PHP vs IRQ). 



The packed status byte.

#### Parameters

| Name | Description |
|---|---|
| `breakFlag` | Value to encode in the Break bit (differs for BRK/PHP vs IRQ). |

#### Returns

The packed status byte.

**Source:** `src/emulators/cpu/CPU65/CPU65.hh`

## Variables

### `Bus * bus`

Pointer to the bus for memory access (not owned).

### `uint8_t A`

Accumulator.

### `uint8_t X`

Index Register X.

### `uint8_t Y`

Index Register Y.

### `uint16_t SP`

Stack Pointer.

### `uint16_t PC`

Program Counter.

### `uint8_t C`

Carry Flag.

### `uint8_t Z`

Zero Flag.

### `uint8_t I`

Interrupt Disable Flag.

### `uint8_t D`

Decimal Mode Flag.

### `uint8_t B`

Break Command Flag.

### `uint8_t V`

Overflow Flag.

### `uint8_t N`

Negative Flag.

### `bool halted`

True if the CPU has hit a KIL/JAM instruction.

### `bool decimalEnabled`

False on the NES (no BCD in the 2A03).

---

*Automatically generated from Doxygen XML.*
