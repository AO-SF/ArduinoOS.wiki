[Back](https://github.com/AO-SF/ArduinoOS/wiki/Home)


# Project Overview
* assembler (non-arduino) - takes assembly file and outputs bytecode, supports most genuine instructions and adds defines, labels, skipLT etc.
* disassembler (non-arduino) - takes a bytecode file from its first argument and outputs disassembled info, one instruction per line, to stdout
* emulator (non-arduino) - a basic emulator for bytecode programs, though far from a full virtual machine (no forking for example). Programs are started as if they were run by the shell - so e.g. stdin & stdout are set up correctly already.  
* minifsbuilder (no-arduino) - takes a directory and creates a minifs volume representing all of the files within the directory (either as a c-header or a flat file)
* kernel (dual) - kernel+operating system designed to run on an Arduino (Mega 2560 in particular). If the ARDUINO preprocessor macro is not defined then anything Arduino-specific is implemented in other ways (e.g. storing EEPROM data in a file, and using stdin/stdout instead of Serial.read() and Serial.write()).

# Memory and Storage
The Arduinos have the following built in storage:

Board | PROGMEM | SRAM | EEPROM
------|---------|------|--------
Uno | 32kb | 2kb | 1kb
Mega | 256kb | 8kb | 4kb

with the corresponding allocations:

Board | /bin et all (PROGMEM) | /tmp (SRAM)  | /etc+/home (EEPROM)
------|----------------|--------------|----------------
Uno | ? | ? | 512b+512b
Mega | 64kb+ | 2kb | 1kb+3kb

So the Mega allows more user and tmp space and we could also include more utility programs.

# File System Structure
* / - root
* /bin - contains essential utilities such as true, sh, cat etc, stored in read-only PROGMEM formatted as a 'minifs'.
* /dev - contains special device files. These are implemented in software.
    * /dev/zero - reads return 0x00, writes succeed
    * /dev/full - reads return 0x00, writes fail
    * /dev/null - reads fail, writes succeed
    * /dev/urandom - PRNG
    * /dev/ttyS0 - connected to USB serial interface on the Arduino, or stdin/stdout otherwise
* /etc - space for configuration files (including startup init script), 1kb, stored in EEPROM formatted as a 'minifs'.
* /home - space for user's files. 1-4kb, stored in EEPROM (or what remains after /etc has its cut) formatted as a 'minifs'.
* /lib - contains assembler library files
* /man - man pages
* /tmp - directory to create temporary files in. 512 bytes - 1kb, stored in SRAM formatted as a 'minifs'.
* /usr/bin - contains non-essential binaries such as uptime and factor

# Processes
Process code consists of bytecode (described below).

Said code would generally be stored in /home or /bin, and so could be read-only. Therefore storage for things such as the current instruction pointer, registers, global variables, the stack and the heap must exist elsewhere. This is achieved by attempting to create a 'working file' for each process as it begins. This file is created in /tmp with RW mode. This allows switching which process is currently running without having to move anything in memory (actually two tmp files per process are used).

The interpreter provides a syscall instruction and also handles multi-threading by running each process for some time slice before moving onto the next one.

# Shell
The shell is currently quite basic but supports the ``cd`` and ``exit`` built-ins and can run scripts or interactively. It can invoke programs/scripts from the current directory or from any in the PATH environment variable. Paths can be absolute, e.g. ``/bin/echo``, or relative, e.g. ``./echo`` or ``../home/tree``. Commands can be ran in the background by appending an ``&`` character to the end, e.g. ``burn &`` (kill later by using ``ps`` and ``kill`` utilities). Comments are supported via ``#``.

# Boot Process
Below is a rough outline of the boot process:

* early kernel initialisation - connecting to Serial on the Arduino, allocating space for /tmp, etc
* kernel inits virtual file system - adds overall structure via virtual directories (adding e.g. root and /dev), as well as adding particular files/volumes such as the dev files (eeprom and ttyS0 included), all of the read-only volumes such as bin, usr/bin, lib and man
* kernel starts the process manager, and adds /bin/init as the first process
* kernel then enters 'main loop', and we enter userspace via init
* init forks itself immediately and the parent hangs forever to keep claim on pid=0, while the child execs /etc/startup
* /etc/startup mounts /dev/eeprom to /home to give the user non-volatile storage
* init then drops into a shell at /bin/sh, at which point booting is complete

# Bytecode
## Overview
16-bit words with 8 registers - r0 through r7. Generally operations use only registers, with separate load/store instructions to access memory. Program code and const variables are kept in a separate read-only region (using lower 32kb range of the address space), while RAM data is stored in a RW'able file (using the upper 32kb range)

Instructions are processed as follows:

* An 8 bit value *i0* is read from program memory at the address in the instruction pointer register (r7), which is then incremented. If the value of *i0* indicates we need to load another byte or two - *i1* and/or *i2* - we do so at the next address(es) and again increment the instruction pointer afterwards. We then combine these three parts to make an 8, 16 or 24 bit instruction.
* The instruction is then parsed, with all register/memory values 'loaded' (so e.g. r0=r0+r1 will be fine despite using r0 more than once).
* Then, if applicable, the result is computed and stored back into the destination register/ram address.

Programs start execution with r7 - the IP register - set to 0, and not much else. The stack pointer (r6) should be set up as one of the first instructions if it is to be used (pointing to somewhere in the upper 32kb RW region). The assembler does this by prepending a single ``set16 r6 constant`` instruction, filling in the value of the constant after calculating how much space the program allocates in RAM (so that the stack is beyond said allocations).

Most syscalls are handled as standard instructions, returning immediately, but some such as waitpid can put the process into a waiting state until an event wakes them up (returning to an active state, and returning from the syscall invocation). 

Note also that no malloc or sbrk type calls are required to allocate RAM - it is simply expanded as written to (currently the process is killed without warning if we run out of RAM - not ideal).

## Registers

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

## Instructions
Instructions are encoded either as one, two or three bytes. For exact details see kernel/bytecode.c but a list of operations is given below (all instructions operate on registers unless stated otherwise):

Bits                  | Name               | Length (bytes) | Description
----------------------|--------------------|----------------|--------------
``00dddsss``          | MemoryStore8       | 1 | *dest=src 8 bit store
``01dddsss``          | MemoryLoad8        | 1 | dest=*src 8 bit load
``10aaasss``          | MemoryXchg8        | 1 | swap byte in memory at addr in reg aaa, with value in reg bbb
``111iiiid.ddxxxxxx`` | ALU operation      | 2 | i is type
1 operand             |                    | 2 |
``1110000d.ddaaa000`` |             AluNot | 2 | dest=~opA
``1110000d.ddaaa001`` |            AluSkip | 2 | if (dest&(1<<opA)) we skip the next instruction (opA is interpreted as a literal constant)
``1110000d.ddsss010`` |         AluStore16 | 2 | *dest=src 16 bit store
``1110000d.ddsss011`` |          AluLoad16 | 2 | dest=*src 16 bit load
``1110000d.ddaaa100`` |           reserved | 2 |
``1110000d.ddaaa101`` |           reserved | 2 |
``1110000d.ddaaa110`` |           reserved | 2 |
``1110000d.ddaaa111`` |           reserved | 2 |
2 operands            |                    | 2 |
``1110000d.ddaaabbb`` |             AluAdd | 2 | dest=opA+opB
``1110001d.ddaaabbb`` |             AluSub | 2 | dest=opA-opB
``1110010d.ddaaabbb`` |             AluMul | 2 | dest=opA*opB
``1110011d.ddaaabbb`` |             AluDiv | 2 | dest=opA/opB
``1110100d.ddaaabbb`` |             AluXor | 2 | dest=opA^opB
``1110101d.ddaaabbb`` |              AluOr | 2 | dest=opA|opB
``1110110d.ddaaabbb`` |             AluAnd | 2 | dest=opA&opB
``1110111d.ddaaabbb`` |             AluCmp | 2 | dest=cmp(opA, opB), see below
``1111000d.ddaaabbb`` |       AluShiftLeft | 2 | dest=opA<<opB
``1111001d.ddaaabbb`` |      AluShiftRight | 2 | dest=opA>>opB
misc                  |                    | 2 |
``1111010d.ddnnnnnn`` |            AluIncN | 2 | dest+=(n+1) repeated inc
``1111011d.ddnnnnnn`` |            AluDecN | 2 | dest-=(n+1) repeated dec
``1111100d.ddxxxxxx`` |           reserved | 2 |
``1111101d.ddxxxxxx`` |           reserved | 2 |
``1111110d.ddxxxxxx`` |           reserved | 2 |
``1111111d.ddxxxxxx`` |           reserved | 2 |
``1100iiii``          | Misc operation (short) | 1 | i is type
``11000000``          | MiscNop            | 1 | null-operation
``11000001``          | MiscSyscall        | 1 | syscall (syscall number in r0)
``11000010 ... 11001111`` |                | 1 | reserved (14 total)
``11010ddd.vvvvvvvv`` | MiscSet8           | 2 | dest=value set to 8 bit constant (upper half cleared)
``11011ddd.vvvvvvvv.vvvvvvvv`` | MiscSet16 | 3 | dest=value set to 16 bit constant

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

## Syscalls
Syscalls are invoked using a special instruction, and use r0 to indicate which syscall to run. Arguments are generally then passed via subsequent registers. As we have a large 16 bit range to assign to functions, they are split into categories, with up to 256 allowed per category.

Category  | N | name   | r0 | r1 | r2 | r3 | r4 | Description
----------|---|--------|----|----|----|----|----|-------------
        0 | 0 | exit   |  0 | status | | | | exit current process with given status
        0 | 1 | getpid |  1 |    |    |    |    | get current process id and store it into r0
        0 | 2 | argc   |  2 |    |    |    |    | returns arg in r0
        0 | 3 | argvn  |  3 |  n | buf | len |  | puts argv[n] into given buf (up to len bytes), returns actual size of argv[n] (which is 0 if n>=argc) 
        0 | 4  | fork  |  4 |    |    |    |    | fork current process. on success the parent's r0 register contains the child PID, while the child's r0 register contains 0. on failure ProcManPidMax is returned
        0 | 5 | exec  |   5 | path | arg1 |arg2|arg3| change current process image to that at the given path. on success does not return
        0 | 6 | waitpid | 6 | pid | timeout |    |    | waits until the given pid has been killed (if pid does not exist to begin with, returns immediately. if the process still exists after timeout seconds, returns anyway (unless timeout=0, in which case timeout is infinite)
        0 | 7 | getpidpath | 7 | pid | buf |   |    | fills buf with path pid is executing, returns 1/0 in r0 based on whether process exists
        0 | 8 | getpidstate | 8 | pid | buf |   |    | fills buf with state of pid as a str, returns 1/0 in r0 based on whether process exists
        0 | 9 | getallcpucounts | 9 | buf | |    |     | TODO: document
        0 | 10 | kill | 10 | pid | |    |     | kill process with given id
        0 | 11 | getpidram | 11 | pid | |    |     | returns size of ram used by process with given pid
        0 | 12 | signal | 12 | pid | signalid | | | send given signal to given process
        1 | 0 | read  | 256 | fd | offset | data | len | number of bytes read stored into r0
        1 | 1 | write | 257 | fd | offset | data | len | number of bytes written stored into r0
        1 | 2 | open   | 258 | path | |    |    | fd stored in r0, returns 0 on failure
        1 | 3 | close   | 259 | fd | |    |    | closes given fd
        1 | 4|dirgetchildn| 260 | fd | n | pathBuf |    | takes fd representing a directory and fills childN's (full absolute) path into given buffer. sets r0=1 on success, 0 on failure
        1 | 5|getpath| 261 | fd | pathBuf |    | | takes fd fills (full absolute) path into given buffer. sets r0=1 on success, 0 on failure
        1 | 6 | resizefile | 262 | path | newSize | | | resize given file, with boolean result stored back into r0. if path does not exist, we attempt to create it also
        1 | 7 | getfilelen | 263 | pathh |      |  | | puts size into r0 (0 if file does not exist, or is a directory)
        1 | 8 | tryreadbyte | 264 | fd | |   |    | attempts to read a byte from the given fd, returning 256 on failure. if no input waiting, returning immediately (unlike standard read syscall)
        1 | 9 | isdir | 265 | pathBuf | |   |    | is the given path a directory? returns boolean result in r0
        1 |10 | fileexists | 266 | pathBuf | |   |    | does the given path exist? returns boolean result in r0
        1 |11 | delete | 267 | pathBuf | |   |    | fails if non-empty dir, among other results. returns boolean result in r0
        2 | 0 | envgetstdinfd | 512 | | |    |    | puts stdinfd into r0
        2 | 1 | envsetstdinfd | 513 | stdinfd | |    |    | sets stdinfd from r1
        2 | 2 | envgetpwd | 514 | pathBuf | |    |    | reads pwd into pathBuf
        2 | 3 | envsetpwd | 515 | pathBuf | |    |    | sets pwd from given pathBuf, pathBuf must be kept around until envsetpwd is called a further time (with a different buffer)
        2 | 4 | envgetpath| 516 | pathBuf | |    |    | reads PATH into pathBuf
        2 | 5 | envsetpath| 517 | pathBuf | |    |    | sets PATH from given pathBuf, pathBuf must be kept around until envsetpath is called a further time (with a different buffer)
        2 | 6 | envgetstdoutfd | 518 | | |    |    | puts stdoutfd into r0
        2 | 7 | envsetstdoutfd | 519 | stdoutfd | |    |    | sets stdoutfd from r1
        3 | 0 |timemonotonic|768|  | |    |    | returns time in seconds since boot in r0
        4 | 0 |registersighandler|1024| signal id | handler addr ||| registers addr as handler for specified signal. if addr is 0 then clears set handler. addr should be less than 256
        5 | 0 |shutdown|1280| | ||| shutdown (busy halts on arduino)
        5 | 1 |mount|1281|type|devicepath|dirpath|| mount given device, of the given format/type, at dirpath. returns boolean success result in r0
        5 | 2 |unmount|1282|devicepath|||| unmount
        5 | 3 |ioctl|1283|fd|commandid|data1|| ioctl


## Signals

Id | Name | Description 
---|------|-------------
0 | interrupt | sent to shell on ctrl+c
1 | user1 | unused by the system itself, can be used freely
2 | user2 | see user1
3 | suicide | request for process to quit, tidy up any open files etc, and then die

## Calling conventions
The syscall instruction takes the syscall id from ``r0``, and then arguments are passed in ``r1``-``r4`` (in all current calls at least, if more than four are needed in the future we will presumably use the stack or put pointers to structures  in ``r1``-``r4``). The kernel only modifies ``r0`` during a syscall, and only then if the syscall requires returning something (though any registers used as arguments to the syscall will also potentially be modified by the code itself to set up the call, of course).

For calling functions the first 5 registers - ``r0``-``r4`` - are used for the first 5 arguments, with any others going on the stack before the return address is pushed. The return value, if any, should be placed in ``r0`` before returning.

# Assembly
## Instructions
Example | Description
--------|--------------
db msg 'test' | reserve 4 bytes filled with 't', 'e', 's' and 't'
dw msgLen 4 | reserve 1 word (2 bytes) and set to the length of msg
mov r0 5 | move constant 5 into register 0
mov r1 r0 | copy register 0 into register 1
add r2 r0 r1 | r2=r0+r1
label loopstart | define a label
jmp loopstart | jump to a label
syscall | perform a syscall (taking id from r0)
push r2 | push 16 bit r2 value onto stack, adjusting stack pointer by 2
call printDec | jump to printDec, saving return address on stack ready for later 'ret' instruction
nostack | this program does not need a stack, saving space in the output (but failing to assemble if e.g. push is used)