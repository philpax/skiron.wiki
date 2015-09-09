Instruction | Opcode | Operands        | Pseudocode          | Description
------------|--------|-----------------|---------------------|-------------
load        | 0x00   | dst, src        | `dst = *src`        | Loads the value located in `[src]` into `dst`.
store       | 0x01   | dst, src        | `*dst = src`        | Stores the value located in `src` into `[dst]`.
move        | 0x02   | dst, src        | `dst = src`         | Copy the value in `src` to `dst`.
add         | 0x03   | dst, src1, src2 | `dst = src1 + src2` | Add `src1` and `src2` together, and store the result in `dst`.
add         | 0x04   | dst, imm14      | `dst = dst + imm14` | Add `imm14` to `dst`, and store the result in `dst`.
sub         | 0x05   | dst, src1, src2 | `dst = src1 - src2` | Subtract `src2` from `src1`, and store the result in `dst`.
mul         | 0x06   | dst, src1, src2 | `dst = src1 * src2` | Multiply `src1` by `src2`, and store the result in `dst`.
div         | 0x07   | dst, src1, src2 | `dst = src1 / src2` | Divide `src1` by `src2`, and store the result in `dst`.
not         | 0x08   | dst, src1       | `dst = ~src`        | Bitwise-NOT `src`, and store the result in `dst`.
and         | 0x09   | dst, src1, src2 | `dst = src1 & src2` | Bitwise-AND `src1` with `src2`, and store the result in `dst`.
or          | 0x0A   | dst, src1, src2 | `dst = src1 \| src2` | Bitwise-OR `src1` with `src2`, and store the result in `dst`.
xor         | 0x0B   | dst, src1, src2 | `dst = src1 ^ src2` | Bitwise-XOR `src1` with `src2`, and store the result in `dst`.
