[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
RISC architecture with 8 registers and 16 bit words. Instructions are 1-3 bytes long. The 64kb of addressable memory is split into two halves - one read-only and the other writable.

# Execution

Programs start execution with r7 - the instruction pointer - set to 0 and all other registers undefined. If the stack is to be used, one of the first things the program should do is set r6 - the stack pointer - to point to somewhere in the upper 32kb writable region of memory. The assembler does this by inserting a single ``set16 r6 constant`` instruction, filling in the value of the constant after calculating how much space the program allocates in RAM via variables (so that the stack is beyond said allocations and grows away from them).

Note that the first two bytes of every program should be set to decimal 42 - that is '//' as ASCII characters - to indicate this is a bytecode file (these are harmless as instructions, translating to ``r5=*r7``, which simply clobbers r5 with data from the start of the executing file).

Most syscalls are handled as standard instructions, returning immediately, but some such as waitpid can put the process into a waiting state until an event wakes them up (returning to an active state, and returning from the syscall invocation).

There are no malloc or sbrk type calls to allocate RAM - it is simply expanded as it is written to (currently the process is killed without warning if we run out of RAM - not ideal).

# Registers

Register | Name | Description
---------|------|-------------
r0 | A | General purpose (syscall id)
r1 | B | General purpose (syscall arg1)
r2 | C | General purpose (syscall arg2)
r3 | D | General purpose (syscall arg3)
r4 | E | General purpose (syscall arg4)
r5 | S | Scratch register used by assembler (general purpose if one avoids all pseudo assembler instructions which use it - see assembler ``noscratch`` command)
r6 | SP | Stack pointer (points just beyond last pushed item, general purpose if one avoids using push, pop, call and ret - see assembler ``nostack`` command)
r7 | IP | Instruction pointer (generally points to the *next* instruction to be run)

# Memory Model
<img src="https://github.com/AO-SF/ArduinoOS/raw/master/images/ArdOsBytecodeMemoryLayoutV2.png" width="400" align="right">

As the word size is 16 bit programs can address 64kb of memory. The lower half of this is read-only and is where the executable file is mapped to (starting at address 0). The upper half on the other hand is writable and is used for dynamic data such as variables and the stack. In the kernel implementation this section is not allocated until it is used, and expands as required.

Note: signal handler addresses are stored in a single byte each and so must reside within the first 256 bytes of the lower memory region. If the handlers are particularly large a trampoline can be used to jump to somewhere beyond the initial 256 bytes.

Note: when reading instructions to execute, the implementation is free to cache memory as it sees fit and so the ``MiscClearInstructionCache`` instruction should be used if using self-modifying code.

# Instructions
Instructions are encoded either as one, two or three bytes. A list of available instructions is given below (all instructions operate on registers unless stated otherwise):

Bits                  | Name               | Length (bytes) | Description
----------------------|--------------------|----------------|--------------
``00dddsss``          | MemoryLoad8        | 1 | dest=*src 8 bit load
``01dddsss``          | MemoryStore8       | 1 | *dest=src 8 bit store
``10ddcccc``          | MemorySet4         | 1 | dest=constant (4 bit set, dest reg must be one of r0-r3)
``1100iiii``          | Misc operation (short) | 1 | i is type
``11000000``          | MiscNop            | 1 | null-operation
``11000001``          | MiscSyscall        | 1 | syscall (syscall number in r0)
``11000010``          | MiscClearInstructionCache | 1 | clear any cached instructions (will slow down execution significantly if used often but is required if the code is modified while running)
``11000011 ``         | illegal instruction | 1 | this byte should never be encountered (it is undefined behavior what happens if it is)
``11000100 ``         | MiscDebug          | 1 | generally causes process state to be written to kernel log
``11000101 ``         | reserved           | 1 | 3 free in this range
``...``               | ...                | 1 |
``11000111``          | reserved           | 1 |
``110010tt.ttdddaaa.vvvvvvvv`` | AluImmediate | 3 | ``dest=opA OP v``: as the ALU instruction of type ``tttt`` (see below), but with the 8 bit constant ``v`` (0-255) in place of register opB. Only for add, sub, mul, div, xor, or, and, cmp, shl, shr, cmps and skipcmp (type 15, where ``ddd`` is the condition) - type 13 is illegal (types 0, 1 and 12 are the relative call, branch and syscall-with-id instructions below)
``11001000.01rrrbbb.oooooooo`` | MiscBranchBitClear | 3 | branch (in the AluImmediate slot of type 1, dec): if bit ``b`` of register ``r`` is clear, add the signed 8 bit offset ``o`` to r7 (jumping -128 to +127 bytes from the next instruction). The assembler makes it from a ``skipXX rN`` followed by a ``jmp``
``11001011.00iiiiii.iiiiiiii`` | MiscSyscallId | 3 | ``r0=i`` then syscall (in the AluImmediate slot of type 12, skip). The assembler makes it from a ``mov r0 ID`` followed by ``syscall``
``11001000.00oooooo.oooooooo`` | MiscCallRel | 3 | relative call (in the AluImmediate slot of type 0, inc): push the return address (the next instruction's) onto the stack in r6 (r6+=2), then add the signed 14 bit offset ``o`` to r7, reaching -8192 to +8191 bytes from the next instruction. Unlike AluCall it leaves r5 alone
``11001100.rrraaaaa.aaaaaaaa`` | MiscLoad8Abs | 3 | ``reg=*addr`` 8 bit load from absolute address ``0x8000+a`` (so 0x8000-0x9FFF, which covers any RAM a process can have)
``11001101.rrraaaaa.aaaaaaaa`` | MiscLoad16Abs | 3 | ``reg=*addr`` 16 bit load from absolute address ``0x8000+a``
``11001110.rrraaaaa.aaaaaaaa`` | MiscStore8Abs | 3 | ``*addr=reg`` 8 bit store to absolute address ``0x8000+a``
``11001111.rrraaaaa.aaaaaaaa`` | MiscStore16Abs | 3 | ``*addr=reg`` 16 bit store to absolute address ``0x8000+a``
``11010ddd.vvvvvvvv`` | MiscSet8           | 2 | dest=value set to 8 bit constant (upper half cleared)
``11011ddd.vvvvvvvv.vvvvvvvv`` | MiscSet16 | 3 | dest=value set to 16 bit constant
``111iiiid.ddxxxxxx`` | ALU operation      | 2 | ``i`` is type
``1110000d.ddnnnnnn`` |            AluIncN | 2 | ``dest+=(n+1)`` repeated inc
``1110001d.ddnnnnnn`` |            AluDecN | 2 | ``dest-=(n+1)`` repeated dec
``1110010d.ddaaabbb`` |             AluAdd | 2 | ``dest=opA+opB``
``1110011d.ddaaabbb`` |             AluSub | 2 | ``dest=opA-opB``
``1110100d.ddaaabbb`` |             AluMul | 2 | ``dest=opA*opB``
``1110101d.ddaaabbb`` |             AluDiv | 2 | ``dest=opA/opB``
``1110110d.ddaaabbb`` |             AluXor | 2 | ``dest=opA^opB``
``1110111d.ddaaabbb`` |              AluOr | 2 | ``dest=opA|opB``
``1111000d.ddaaabbb`` |             AluAnd | 2 | ``dest=opA&opB``
``1111001d.ddaaabbb`` |             AluCmp | 2 | ``dest=cmp(opA, opB)``, see below
``1111010d.ddaaabbb`` |       AluShiftLeft | 2 | ``dest=opA<<opB``
``1111011d.ddaaabbb`` |      AluShiftRight | 2 | ``dest=opA>>opB``
``1111100d.ddaaabbb`` |            AluSkip | 2 | ``if (dest&(1<<opA))`` we skip the next ``opB+1`` instructions (opA and opB are interpreted as literal constants)
``1111101d.ddsss000`` |             AluNot | 2 | ``dest=~opA``
``1111101d.ddsss001`` |         AluStore16 | 2 | ``*dest=src`` 16 bit store
``1111101d.ddsss010`` |          AluLoad16 | 2 | ``dest=*src`` 16 bit load
``1111101d.ddsss011`` |          AluPush16 | 2 | ``*dest=src, dest+=2`` 16 bit push
``1111101d.ddsss100`` |           AluPop16 | 2 | ``src-=2, dest=*src`` 16 bit pop
``1111101a.aasss101`` |            AluCall | 2 | jump to address in reg A, pushing return addr onto stack pointed to by reg S
``1111101a.aabbb110`` |           AluXchg8 | 2 | swap byte in memory at addr in reg aaa, with value in reg bbb
``1111101d.ddsss111`` |           AluClz | 2 | count number of leading zeros in value in reg sss, placing result into reg ddd (which can be 0 to 16)
``1111110d.ddaaabbb`` |       AluCmpSigned | 2 | ``dest=cmps(opA, opB)``, as cmp but less/greater compare as signed (two's complement) values (assembler: ``cmps``)
``1111111c.ccaaabbb`` |        AluSkipCmp | 2 | compare-and-skip: skip the next instruction (always exactly one) if ``opA COND opB``, where ``ccc`` is the condition: 0 eq, 1 neq, 2 lt, 3 le, 4 gt, 5 ge (unsigned), 6 lts, 7 ges (signed). The assembler makes signed gt/le by swapping the operands (or with a constant, using the other condition with the constant plus one). Saves the cmp, and a register, of ``cmp``+``skipXX``

The instruction length can be found from the first byte alone: below 0xC8 is 1 byte, 0xC8-0xCF is 3 bytes, 0xD0-0xD7 is 2 bytes, 0xD8-0xDF is 3 bytes and 0xE0 upwards is 2 bytes.

There is no copy instruction, although one can use e.g. dest=src|src. Flow control can be achieved by directly manipulating the instruction pointer in r7, or by the skip and skipcmp alu instructions.

dest=cmp(opA, opB) produces a bit-field with the following bits set if the condition is true (where 0 is the LSB, with all other bits set to 0):

Bit | Condition
--|------------------
0 | opA==opB (equal)
1 | opA==0 (equal zero)
2 | opA!=opB (not equal)
3 | opA!=0 (not equal zero)
4 | opA<opB (less than)
5 | opA<=opB (less equal)
6 | opA>opB (greater than)
7 | opA>=opB (greater equal)

All comparisons in cmp are unsigned. cmps (AluCmpSigned) sets the same bits but compares opA and opB as signed 16 bit values for bits 4-7 (e.g. 65535, i.e. -1, is less than 1), so the usual ``skiplt`` etc. work with it unchanged.

# Calling conventions
The syscall instruction takes the syscall id from ``r0``, and then arguments are passed in ``r1``-``r4``. The kernel only modifies ``r0`` during a syscall, and only then if the syscall actually requires returning something.

For calling standard functions, the first 5 registers - ``r0``-``r4`` - are used for the first 5 arguments, with any others going on the stack in left-to-right order, with the return address pushed after. The return value, if any, should be placed in ``r0`` before returning. The caller handles restoring the stack after the function returns.

