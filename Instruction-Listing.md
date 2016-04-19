## load
Loads the value located in `[src]` into `dst`.

* *Opcode*: `0x00`
* *Operand Format*: `dst, src`

## store
Stores the value located in `src` into `[dst]`.

* *Opcode*: `0x01`
* *Operand Format*: `dst, src`

## loadli
Load the immediate into the lower half of `src`.

* *Opcode*: `0x02`
* *Operand Format*: `dst, imm`

## loadui
Load the immediate into the upper half of `src`.

* *Opcode*: `0x03`
* *Operand Format*: `dst, imm`

## add
Add `src1` and `src2` together, and store the result in `dst`.

* *Opcode*: `0x04`
* *Operand Format*: `dst, src, src`

## Unallocated opcode

## add
Add the immediate to `src`, and store the result in `dst`.

* *Opcode*: `0x06`
* *Operand Format*: `dst, src, imm`

## sub
Subtract `src2` from `src1`, and store the result in `dst`.

* *Opcode*: `0x07`
* *Operand Format*: `dst, src, src`

## mul
Multiply `src1` by `src2`, and store the result in `dst`.

* *Opcode*: `0x08`
* *Operand Format*: `dst, src, src`

## div
Divide `src1` by `src2`, and store the result in `dst`.

* *Opcode*: `0x09`
* *Operand Format*: `dst, src, src`

## not
Bitwise-NOT `src`, and store the result in `dst`.

* *Opcode*: `0x0A`
* *Operand Format*: `dst, src`

## and
Bitwise-AND `src1` with `src2`, and store the result in `dst`.

* *Opcode*: `0x0B`
* *Operand Format*: `dst, src, src`

## or
Bitwise-OR `src1` with `src2`, and store the result in `dst`.

* *Opcode*: `0x0C`
* *Operand Format*: `dst, src, src`

## xor
Bitwise-XOR `src1` with `src2`, and store the result in `dst`.

* *Opcode*: `0x0D`
* *Operand Format*: `dst, src, src`

## shl
Shift `src1` by `src2` bits to the left, and store the result in `dst`.

* *Opcode*: `0x0E`
* *Operand Format*: `dst, src, src`

## shr
Shift `src1` by `src2` bits to the right, and store the result in `dst`.

* *Opcode*: `0x0F`
* *Operand Format*: `dst, src, src`

## cmp
Compare `dst` to `src`, and update the flags register appropriately.

* *Opcode*: `0x10`
* *Operand Format*: `dst, src`

## j
Jump to the given label unconditionally.

* *Opcode*: `0x11`
* *Operand Format*: `label`

## je
If the zero flag is set, jump to the given label.

* *Opcode*: `0x12`
* *Operand Format*: `label`

## jne
If the zero flag is not set, jump to the given label.

* *Opcode*: `0x13`
* *Operand Format*: `label`

## jgt
If the greater flag is set, jump to the given label.

* *Opcode*: `0x14`
* *Operand Format*: `label`

## jlt
If the less flag is set, jump to the given label.

* *Opcode*: `0x15`
* *Operand Format*: `label`

## call
Store the current instruction pointer in `ra`, and then jump to the given label.

* *Opcode*: `0x16`
* *Operand Format*: `label`

## Unallocated opcodes (40 free)

## halt
Halt operation.

* *Opcode*: `0x3F`

## callsv
Push the current return address, call the given label, and pop the return address.

* *Opcode*: Pseudo

## dw
Create a word containing `arg2`.

* *Opcode*: Pseudo

## jr
Jump to the given register.

* *Opcode*: Pseudo

## loadi
Load the given 32-bit immediate, or label, into a register.

* *Opcode*: Pseudo

## move
Copy the value in `src` to `dst`.

* *Opcode*: Pseudo

## pop
Pop the given register from the stack (i.e. `load register, sp; add sp, 4`).

* *Opcode*: Pseudo

## push
Push the given register onto the stack (i.e. `add sp, -4; store sp, register`).

* *Opcode*: Pseudo

## rep
Repeat the following instruction `arg1` times.

* *Opcode*: Pseudo

