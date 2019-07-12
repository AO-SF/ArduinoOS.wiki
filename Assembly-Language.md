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
| label loopstart | define a label |
| jmp loopstart | jump to a label |
| syscall | perform a syscall (taking id from r0) |
| push16 r2 | push 16 bit r2 value onto stack, adjusting stack pointer by 2 |
| call printDec | jump to printDec, saving return address on stack ready for later 'ret' instruction |
| nostack | this program does not need a stack, saving space in the output (but failing to assemble if e.g. push is used) |
