## Encoding A
Used for three-register instructions.

### Field Layout
6 bits | 2 bits | 2 bits | 6 bits | 6 bits | 6 bits | 2 bits | 2 bits
--- | --- | --- | --- | --- | --- | --- | ---
`opcode` | `encoding` | `variant` | `register1` | `register2` | `register3` | `padding` | `operandSize`

* `opcode` (`ubyte`, 6 bits): The opcode number.
* `encoding` (`Encoding`, 2 bits): The encoding in use.
* `variant` (`Variant`, 2 bits): The variant/modifier to apply to register3.
* `register1` (`Register`, 6 bits): The destination register.
* `register2` (`Register`, 6 bits): The first source register.
* `register3` (`Register`, 6 bits): The second source register.
* `padding` (`ubyte`, 2 bits)
* `operandSize` (`OperandSize`, 2 bits): The sizes of the operands being used.

## Encoding B
Used for one-register, one-immediate instructions.

### Field Layout
6 bits | 2 bits | 2 bits | 6 bits | 14 bits | 2 bits
--- | --- | --- | --- | --- | ---
`opcode` | `encoding` | `variant` | `register1` | `immediateB` | `operandSize`

* `opcode` (`ubyte`, 6 bits): The opcode number.
* `encoding` (`Encoding`, 2 bits): The encoding in use.
* `variant` (`Variant`, 2 bits): The variant/modifier to apply to immediateB.
* `register1` (`Register`, 6 bits): The destination/source register.
* `immediateB` (`int`, 14 bits): The encoded signed immediate value.
* `operandSize` (`OperandSize`, 2 bits): The sizes of the operands being used.

## Encoding B16
Used for one-register, one-16-bit-immediate instructions. This is not a real encoding: it is the result of using Encoding B with an instruction that doesn't use operandSize.

### Field Layout
6 bits | 2 bits | 2 bits | 6 bits | 16 bits
--- | --- | --- | --- | ---
`opcode` | `encoding` | `variant` | `register1` | `immediateB16`

* `opcode` (`ubyte`, 6 bits): The opcode number.
* `encoding` (`Encoding`, 2 bits): The encoding in use.
* `variant` (`Variant`, 2 bits): The variant/modifier to apply to immediateB.
* `register1` (`Register`, 6 bits): The destination/source register.
* `immediateB16` (`uint`, 16 bits): The unsigned 16-bit encoded immediate value.

## Encoding C
Used for one-immediate instructions.

### Field Layout
6 bits | 2 bits | 2 bits | 20 bits | 2 bits
--- | --- | --- | --- | ---
`opcode` | `encoding` | `variant` | `immediateC` | `operandSize`

* `opcode` (`ubyte`, 6 bits): The opcode number.
* `encoding` (`Encoding`, 2 bits): The encoding in use.
* `variant` (`Variant`, 2 bits): The variant/modifier to apply to immediateC.
* `immediateC` (`int`, 20 bits): The encoded signed immediate value.
* `operandSize` (`OperandSize`, 2 bits): The sizes of the operands being used.

## Encoding D
Used for two-register, one-immediate instructions.

### Field Layout
6 bits | 2 bits | 2 bits | 6 bits | 6 bits | 8 bits | 2 bits
--- | --- | --- | --- | --- | --- | ---
`opcode` | `encoding` | `variant` | `register1` | `register2` | `immediateD` | `operandSize`

* `opcode` (`ubyte`, 6 bits): The opcode number.
* `encoding` (`Encoding`, 2 bits): The encoding in use.
* `variant` (`Variant`, 2 bits): The variant/modifier to apply to register3.
* `register1` (`Register`, 6 bits): The destination register.
* `register2` (`Register`, 6 bits): The source register.
* `immediateD` (`int`, 8 bits): The encoded signed immediate value.
* `operandSize` (`OperandSize`, 2 bits): The sizes of the operands being used.

