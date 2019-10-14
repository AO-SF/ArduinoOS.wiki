[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
<img src="https://github.com/AO-SF/ArduinoOS/raw/master/images/ArdOsBytecodeMemoryLayoutV2.png" width="400" align="right">

16-bit words with 8 registers - r0 through r7. Generally operations use only registers, with separate load/store instructions to access memory (so a RISC architecture). Program code and const variables are kept in a separate read-only region (using the lower 32kb range of the address space), while RAM data is stored in a RW'able file (using the upper 32kb range).

Instructions are processed as follows:

* An 8 bit value *i0* is read from program memory at the address in the instruction pointer register (r7), which is then incremented. If the value of *i0* indicates we need to load another byte or two - *i1* and/or *i2* - we do so at the next address(es) and again increment the instruction pointer afterwards. We then combine these three parts to make an 8, 16 or 24 bit instruction.
* The instruction is then fully parsed, with all register/memory values 'loaded' (so e.g. r0=r0+r1 will be fine despite using r0 more than once).
* Then, if applicable, the result is computed and stored back into the destination register/ram address.

Programs start execution with r7 - the IP register - set to 0, and not much else. The first two magic bytes should be set to decimal 42 - that is '//' as ASCII characters - to indicate this is a bytecode file (these are harmless as instructions, translating to ``r5=*r7``, which simply clobbers r5 with data from the start of the executing file). The stack pointer r6 should be set up as one of the first instructions after the two magic bytes, if it is to be used, to point to somewhere in the upper 32kb RW region. The assembler does this by inserting a single ``set16 r6 constant`` instruction, filling in the value of the constant after calculating how much space the program allocates in RAM (so that the stack is beyond said allocations).

Most syscalls are handled as standard instructions, returning immediately, but some such as waitpid can put the process into a waiting state until an event wakes them up (returning to an active state, and returning from the syscall invocation).

Note also that no malloc or sbrk type calls are required to allocate RAM - it is simply expanded as written to (currently the process is killed without warning if we run out of RAM - not ideal).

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

# Instructions
Instructions are encoded either as one, two or three bytes. For exact details see kernel/bytecode.c but a list of operations is given below (all instructions operate on registers unless stated otherwise):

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
``11000101 ``         | reserved           | 1 | 11 free in this range
``...``               | ...                | 1 |
``11001111``          | reserved           | 1 |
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
``1111110d.ddxxxxxx`` |           reserved | 2 |
``1111111d.ddxxxxxx`` |           reserved | 2 |

There is no copy instruction, although one can use e.g. dest=src|src. Flow control can be achieved by directly manipulating the instruction pointer in r7, or by the skip alu instruction.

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

# Calling conventions
The syscall instruction takes the syscall id from ``r0``, and then arguments are passed in ``r1``-``r4``. The kernel only modifies ``r0`` during a syscall, and only then if the syscall requires returning something (though any registers used as arguments to the syscall will also probably be clobbered by the code itself to set up the call, of course).

For calling standard functions, the first 5 registers - ``r0``-``r4`` - are used for the first 5 arguments, with any others going on the stack before the return address is pushed. The return value, if any, should be placed in ``r0`` before returning.
