# Opcode Encoding
Fixed-size 32-bit encoding of every opcode (in the style of MIPS/ARM).

## Encoding A
8 bits | 3 bits               | 7 bits     | 7 bits     | 7 bits     |
-------|----------------------|------------|------------|------------|
Opcode | Opcode-dependent (X) | Register 1 | Register 2 | Register 3 |

The interpretation of the X bits depends on the opcode being executed. For example, for an arithmetic operation, they may be used to control the size of the operation (8-bit, 16-bit, or 32-bit).

## Encoding B
8 bits | 3 bits               | 7 bits     | 14 bits          |
-------|----------------------|------------|------------------|
Opcode | Opcode-dependent (X) | Register 1 | Signed immediate |

The interpretation of the 14-bit signed immediate depends on the opcode being executed. For example, `add r0, 256` could be represented using this encoding.