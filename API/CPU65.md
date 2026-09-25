# `CPU65`

**Type:** class

Emulates a MOS 6502-compatible CPU: registers, status flags, addressing modes, and the full documented + illegal instruction set, driven via a Bus for all memory access.

## Inheritance

- `CPU`

## Functions

### `unknown(uint16_t addr, uint32_t & cycles)`

**Return type:** `void`

ISC/ISB: increment memory then SBC.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr, uint32_t & cycles)`

**Return type:** `void`

SLO: shift memory left then OR into the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr, uint32_t & cycles)`

**Return type:** `void`

RLA: rotate memory left then AND into the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr, uint32_t & cycles)`

**Return type:** `void`

SRE: shift memory right then EOR into the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr, uint32_t & cycles)`

**Return type:** `void`

RRA: rotate memory right then ADC into the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr, uint8_t high)`

**Return type:** `void`

AHX/SHA: store (A & X & high-byte-of-address+1) to memory.

addr


High-order byte source for the unstable high-address AND. 




high


High byte of the effective address, used in the AND.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr)`

**Return type:** `void`

SHY: store (Y & high-byte-of-address+1) to memory.

addr


Effective address to write to.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr)`

**Return type:** `void`

SHX: store (X & high-byte-of-address+1) to memory.

addr


Effective address to write to.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr)`

**Return type:** `void`

TAS/SHS: transfer (A & X) to SP, then store (SP & high-byte+1).

addr


Effective address to write to.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

XAA/ANE: unstable AND of A, X and an immediate value.

value


Immediate operand.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr, uint32_t & cycles)`

**Return type:** `void`

DCP: decrement memory then compare with the accumulator.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

ALR/ASR: AND accumulator with immediate, then LSR the result.

value


Immediate operand.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

ARR: AND accumulator with immediate, then ROR with special flags.

value


Immediate operand.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

AXS/SBX: AND A with X, subtract immediate, store in X.

value


Immediate operand.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t addr, uint32_t & cycles)`

**Return type:** `void`

LAS/LAR: AND memory with SP, load result into A, X and SP.

addr


Effective address of the memory operand. 




cycles


Running cycle counter, incremented by this access.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

ANC: AND accumulator with immediate, copy bit 7 into carry.

value


Immediate operand.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(Bus * bus)`

Construct the CPU bound to a system bus.

bus


Bus used for all memory reads/writes. Not owned.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Reset the CPU per the CPU interface (delegates to resetCPU()).

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Reset registers, flags and the program counter (read from the reset vector) to their power-up state.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `uint32_t`

Fetch, decode and execute the next instruction.

Number of CPU cycles consumed by the instruction.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles, uint16_t address)`

**Return type:** `uint8_t`

Read a byte from memory via the bus, accounting for cycles.

cycles


Running cycle counter, incremented by this access. 




address


Address to read from. 



The byte value at that address.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles, uint16_t address, uint8_t value)`

**Return type:** `void`

Write a byte to memory via the bus, accounting for cycles.

cycles


Running cycle counter, incremented by this access. 




address


Address to write to. 




value


Byte value to write.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint16_t address, uint8_t value)`

**Return type:** `void`

Write a byte to memory via the bus without cycle accounting.

address


Address to write to. 




value


Byte value to write.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles, uint16_t & address)`

**Return type:** `void`

Compute a zero-page,X address, wrapping within the zero page.

cycles


Running cycle counter, incremented by this addressing mode. 




address


In/out: base zero-page address, updated to the indexed address.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles, uint16_t & address)`

**Return type:** `void`

Compute a zero-page,Y address, wrapping within the zero page.

cycles


Running cycle counter, incremented by this addressing mode. 




address


In/out: base zero-page address, updated to the indexed address.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles)`

**Return type:** `uint8_t`

Fetch the byte at PC and advance PC by one.

cycles


Running cycle counter, incremented by this fetch. 



The fetched byte.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles)`

**Return type:** `uint16_t`

Fetch a little-endian 16-bit word at PC and advance PC by two.

cycles


Running cycle counter, incremented by this fetch. 



The fetched 16-bit value.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after an LDA.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value, uint16_t result)`

**Return type:** `void`

Update C/V/Z/N flags after an ADC.

value


Operand added to the accumulator. 




result


Full-width result of the addition, before truncation.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after an AND.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles)`

**Return type:** `void`

Update C/Z/N flags after an ASL.

cycles


Running cycle counter (unused for flag computation, kept for symmetry).

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

Update Z/V/N flags after a BIT test.

value


Memory operand tested against the accumulator.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

Update C/Z/N flags after a CMP.

value


Memory operand compared against the accumulator.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

Update C/Z/N flags after a CPX.

value


Memory operand compared against X.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

Update C/Z/N flags after a CPY.

value


Memory operand compared against Y.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

Update Z/N flags after a DEC.

value


Decremented memory value.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after a DEX.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after a DEY.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after an EOR.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

Update Z/N flags after an INC.

value


Incremented memory value.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after an INX.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after an INY.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after an LDX.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after an LDY.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles)`

**Return type:** `void`

Update C/Z/N flags after an LSR.

cycles


Running cycle counter (kept for symmetry with aslSetFlags).

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after an ORA.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after a PLA.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t value)`

**Return type:** `void`

Restore processor status flags after a PLP.

value


Status byte pulled from the stack.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles)`

**Return type:** `void`

Update C/Z/N flags after a ROL.

cycles


Running cycle counter (kept for symmetry).

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles)`

**Return type:** `void`

Update C/Z/N flags after a ROR.

cycles


Running cycle counter (kept for symmetry).

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles)`

**Return type:** `void`

Restore flags and PC after an RTI.

cycles


Running cycle counter, incremented by the stack pulls.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t oldA, uint8_t value, uint16_t result)`

**Return type:** `void`

Update C/V/Z/N flags after an SBC.

oldA


Accumulator value before the subtraction. 




value


Operand subtracted from the accumulator. 




result


Full-width result of the subtraction, before truncation.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after a TAX.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after a TAY.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after a TSX.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after a TXA.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown()`

**Return type:** `void`

Update Z/N flags after a TYA.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles, uint8_t v)`

**Return type:** `void`

Push a byte onto the stack and decrement SP.

cycles


Running cycle counter, incremented by this access. 




v


Byte value to push.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles)`

**Return type:** `uint8_t`

Increment SP and pull a byte from the stack.

cycles


Running cycle counter, incremented by this access. 



The pulled byte.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t v)`

**Return type:** `uint8_t`

Arithmetic shift left, updating carry from the vacated bit.

v


Value to shift. 



Shifted value.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t v)`

**Return type:** `uint8_t`

Logical shift right, updating carry from the vacated bit.

v


Value to shift. 



Shifted value.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t v)`

**Return type:** `uint8_t`

Rotate left through carry.

v


Value to rotate. 



Rotated value.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t v)`

**Return type:** `uint8_t`

Rotate right through carry.

v


Value to rotate. 



Rotated value.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t v)`

**Return type:** `void`

Add with carry into the accumulator, updating flags.

v


Operand to add.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint8_t v)`

**Return type:** `void`

Subtract with carry (borrow) from the accumulator, updating flags.

v


Operand to subtract.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles, uint8_t idx, bool write)`

**Return type:** `uint16_t`

Resolve an absolute,X or absolute,Y indexed address, adding the extra page-crossing cycle when the access is a read.

cycles


Running cycle counter, incremented as needed. 




idx


Index register value (X or Y) to add to the base address. 




write


True if this address is for a write (no penalty-cycle skip). 



The resolved effective address.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(uint32_t & cycles, bool cond)`

**Return type:** `void`

Perform a relative branch if cond is true, consuming extra cycles when the branch is taken and/or crosses a page.

cycles


Running cycle counter, incremented as needed. 




cond


Condition controlling whether the branch is taken.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

### `unknown(bool breakFlag)`

**Return type:** `uint8_t`

Build the processor status byte from the individual flags.

breakFlag


Value to encode in the Break bit (differs for BRK/PHP vs IRQ). 



The packed status byte.

**Source:** `src/emulators/CPU/CPU65/CPU65.hh`

## Variables

### `Bus * unknown`

Pointer to the bus for memory access (not owned).

### `uint8_t unknown`

Accumulator.

### `uint8_t unknown`

Index Register X.

### `uint8_t unknown`

Index Register Y.

### `uint16_t unknown`

Stack Pointer.

### `uint16_t unknown`

Program Counter.

### `uint8_t unknown`

Carry Flag.

### `uint8_t unknown`

Zero Flag.

### `uint8_t unknown`

Interrupt Disable Flag.

### `uint8_t unknown`

Decimal Mode Flag.

### `uint8_t unknown`

Break Command Flag.

### `uint8_t unknown`

Overflow Flag.

### `uint8_t unknown`

Negative Flag.

### `bool unknown`

True if the CPU has hit a KIL/JAM instruction.

---

*Automatically generated from Doxygen XML.*
