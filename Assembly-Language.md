[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
TODO

# Example Instructions

| Example | Description |
| --------|-------------- |
| db msg 'test' | reserve 4 bytes filled with 't', 'e', 's' and 't' |
| dw msgLen 4 | reserve 1 word (2 bytes) and set to the length of msg |
| mov r0 5 | move constant 5 into register 0 |
| mov r1 r0 | copy register 0 into register 1 |
| add r2 r0 r1 | r2=r0+r1 |
| and r2 r0 0x77 | r2=r0&0x77 - the second operand of add, sub, mul, div, xor, or, and, cmp, cmps, shl and shr can be a constant 0-255 (a number, character, or `const`) instead of a register |
| load16 r0 counter | load the 16 bit variable `counter` (from `ab`/`aw`) straight into r0 - load8, load16, store8 and store16 can take an address instead of an address register |
| store8 flag r1 | store the low byte of r1 into the variable `flag` |
| label loopstart | define a label |
| jmp loopstart | jump to a label |
| syscall | perform a syscall (taking id from r0) |
| push16 r2 | push 16 bit r2 value onto stack, adjusting stack pointer by 2 |
| cmp r0 r1 r2 then skipeq r0 | compare r1 and r2, setting bits in r0 (see [Bytecode Language](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language)), then skip the next instruction if the 'equal' bit is set (skipneq, skiplt, skiple, skipgt, skipge, skipeqz, skipneqz and skip0-skip7 test the other bits). If the next line is a pseudo instruction made of several machine instructions (e.g. push8) all of them are skipped |
| skiplt r1 r2 | compare-and-skip: skip the next instruction if r1<r2, in one 2 byte instruction (no cmp needed). Conditions: skipeq, skipneq, skiplt, skiple, skipgt, skipge (unsigned) and skiplts, skiples, skipgts, skipges (signed) |
| skipge r1 10 | compare-and-skip with a constant 0-255 (3 bytes; skipgts and skiples take 0-254). Compare-and-skip always skips exactly one machine instruction, so the assembler rejects it before e.g. push8 or pop8 - jmp and call are fine |
| call printDec | jump to printDec, saving return address on stack ready for later 'ret' instruction. Labels within 8 KB use the 3 byte relative call; others a set16 into r5 then a call through it (5 bytes, 2 instructions). Either way, treat r5 as clobbered |
| call r1 | call the address in r1 (e.g. from a table made with dw) |
| skipneq r0 then jmp label | the assembler fuses these into one 3 byte 'branch if bit clear' instruction when label is within 128 bytes (and likewise ``mov r0 SyscallIdX`` then ``syscall`` into a 3 byte syscall with id). It does not when a label is between the two, or the line before them is a skip (which would then skip both) |
| nostack | this program does not need a stack, saving space in the output (but failing to assemble if e.g. push is used) |
