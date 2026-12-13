[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a follow-up guide to [Writing User Space Programs](https://github.com/AO-SF/ArduinoOS/wiki/Writing-User-Space-Programs), giving more information and showing more advanced techniques, along with more examples.

# Requirements
* Ensure you have completed and are comfortable with part 1 - [Writing User Space Programs](https://github.com/AO-SF/ArduinoOS/wiki/Writing-User-Space-Programs).

# Assembler Instructions
Most bytecode instructions (see [here](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language#Instructions) for a list) are mapped one-to-one with assembly instructions - such as ``add``, ``cmp``, ``load8``, ``nop`` and ``syscall`` - and can be used as expected. However, to make programming easier the assembler also provides various *pseudo* instructions, each of which may require several bytecode instructions in the final executable.

An example of such an instruction is `ret` which is actually compiled to a pop16 instruction to pop the return address of the stack into the IP register (instruction pointer register - see [here](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language#Registers)). Another example is `mov` which can actually end up being `set4`, `set8`, `set16` or `or` (the latter used to copy one register to another).

# Flow Control
While there are no explicit *if* or *loop* constructs in either bytecode or assembly, the assembler does support labels and adds a `jmp` instruction, allowing jumps to known locations. When compiled this is simply converted into a `set4`/`set8`/`set16` instruction with the IP register as the destination and the correct address as the constant.

```asm
; label and jmp example - infinite loop
label loopstart
jmp loopstart
```

The affect whether or not a program actually jumps it is common to use the `cmp` instruction, followed by one of the `skipX` family of pseudo assembly instructions, followed finally by a `jmp`. The first instruction compares two registers (or one register with zero) and produces a bitset with information of the result of various comparisons (such as ``opA<opB``). The second takes this bitset and inspects one of the bits - which one depends on which version of `skipX` is used (such as ``skiplt`` for the bit representing the less-than comparison result) - and if the bit is set the next instruction is skipped. This essentially means that if the condition is true we will skip over the `jmp` and ignore it, continuing execution beyond it, and if the condition is false we will execute the `jmp` and start executing alternative code.

```asm
; cmp and skipX example - check return value of open syscall

db file '/dev/urandom',0

mov r0 258 ; place open syscall id into r0
mov r1 file ; place pointer to file into r1 as first argument
syscall ; execute open syscall

cmp r1 r0 r0 ; compare r0 with zero which signifies an invalid fd (2nd operand to `cmp` can be anything in this case)
skipneqz r1 ; if comparison of r0 returned not-equal-zero then skip the next jmp
jmp openfailure ; so on success this is skipped, otherwise we jump to the failure code

label opensuccess
...

label openfailure
...
```

The `call` and `ret` instructions also affect flow control - they are described in the [Functions and the Stack](#Functions-and-the-Stack) section below.

# Invoking System Calls (syscalls)
System calls are used to interface with the kernel and provide extra functionality to user space processes. Uses include accessing the file system and controlling processes. The ``syscall`` instruction invokes a system call, taking the call id in register `r0` to identify which operation to perform, followed by any arguments in registers `r1` through `r4`, and placing any return value into `r0`.


```asm
; syscall example - grab our PID and return it as exit status
mov r0 1 ; place id of getPid syscall into r0
syscall ; execute getPid syscall
mov r1 r0 ; move returned PID from r0 to r1 to be 1st argument of exit syscall
mov r0 0 ; place id of exit syscall into r0
syscall ; execute exit syscall
```

Most system calls are essential as otherwise there would be no way to achieve the same effect in user space. However, there are a group of calls which exist only as to provide faster, native versions of logic which could otherwise be implemented in bytecode. ``memmove`` and ``strchr`` are examples of such calls. While it is recommended to use these for speed, it is usually best to use the asm standard library functions which will invoke these calls for you, such as ``strlen`` from ``lib/std/str/strlen.s`` which uses the `strchrnul` call internally.

See [System Calls](https://github.com/AO-SF/ArduinoOS/wiki/System-Calls) for a full list of such calls and their arguments.

# Constants and Variables
In the previous section we invoked system calls using harcoded *magic numbers* for values such as the call id. Clearly a constant defined someone once would be a better solution. The assembler provides the `const` instruction for this, which can be seen used in the library file `lib/sys/syscall.s`:

```asm
; Syscall ids
const SyscallIdExit 0
const SyscallIdGetPid 1
const SyscallIdArgc 2
const SyscallIdArgvN 3
const SyscallIdFork 4
const SyscallIdExec 5
const SyscallIdWaitPid 6
const SyscallIdGetPidPath 7
...
```

We can thus update our example from the previous section.

```asm
; improved syscall example - grab our PID and return it as exit status without using magic numbers

require lib/sys/syscall.s

mov r0 SyscallIdGetPid ; place id of getPid syscall into r0
syscall ; execute getPid syscall
mov r1 r0 ; move returned PID from r0 to r1 to be 1st argument of exit syscall
mov r0 SyscallIdExit ; place id of exit syscall into r0
syscall ; execute exit syscall
```

Note that constants defined in this way are substituted at compile-time, and so do not occupy any space in the final executable. For this reason, it makes no sense to try to make a pointer to such data and it is not suited to arrays of data such as strings. For constants such as strings, it is better to use one of the `define` instructions - either `db` to define some bytes or `dw` to define some 16-bit words. The examples below show the supported syntax:

```asm
db magicNumber 42 ; define a singe byte
db msg 'Hello world!\n',0 ; define a series of bytes
dw data 2,15,65535 ; define 3 words using 6 bytes
dw misc -1,0x10,SomeConst ; numbers can be negative or hex (0x...), and constants can be used
dw handlers handlerA,handlerB ; a table of label addresses (other defines and allocations work too)
```

Strings support the escape sequences `\n`, `\t`, `\r`, `\0` and `\\`. An unknown symbol in a list is an error. One line can hold at most 1 KB of data, but consecutive `db`/`dw` lines are placed one after another in memory, so a larger table can be split over several lines (only the first needs to be referred to). A table of labels pairs with `call rX`, which calls the address held in a register:

```asm
mov r1 handlers ; call handlers[r0]
add r1 r1 r0
add r1 r1 r0
load16 r1 r1
call r1
```

> Note that these constants are very much that - constant. They are placed in the first half of memory which is read-only and so any attempt to write to one will result in the process being killed by the kernel. See the memory model on the [bytecode page](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language) for more information.

True variables can be created with the two allocation commands `ab` and `aw`. These allocate a region of memory somewhere in the RW section, with enough space for the specified number of bytes or words, and create a symbol which points to the base address of the chosen location.

```asm
ab flag 1 ; allocate a single byte to use as a boolean flag
ab pathBuf PathMax ; allocate (64) bytes to hold a file path
aw cpuCounts PidMax ; allocate an array of 16 bit words to hold return from `GetAllCpuCounts` system call
```

Note that the definitions above do not assign any data to the memory regions they allocate, which could contain any values initially. As the bytecode is a RISC style instruction set - with operations generally acting on registers not memory - variables must usually be read/written by using the `load8`/`load16` and `store8`/`store16` instructions. These take either a register holding the address, or the variable itself (an absolute address, which must be in RAM - which is always the case for `ab`/`aw` variables - and saves an instruction):

```asm
; set flag to true
mov r1 1
store8 flag r1 ; the same as 'mov r0 flag' then 'store8 r0 r1', but one instruction

; print file path
mov r0 pathBuf
call puts0

; access 2nd cpu count
mov r0 cpuCounts
inc2 r0 ; move to 2nd element by advancing address by 2 bytes (16 bits)
load16 r1 r0 ; r1 now contains values of cpuCounts[1]
```

Similarly the second operand of `add`, `sub`, `mul`, `div`, `xor`, `or`, `and`, `cmp`, `cmps`, `shl` and `shr` can be a constant from 0 to 255 rather than a register, e.g. `and r1 r0 0x0F` or `cmp r1 r0 '\n'`, which saves loading the constant into a register first (larger constants still need a `mov` into a register).

# Functions and the Stack
While techically optional via the `nostack` assembler directive, almost every program will want to use the stack. It allows creating and calling functions (or more importantly returning back from them) and protecting registers during such calls (or other operations where registers are tight).

The stack is implemented via the `SP` register - `r6` - which as the program starts is setup by an instruction inserted by the assembler to point into the RW section of process memory, just beyond the last allocation (see [Constants and Variables](#Constants-and-Variables)). The SP register always points just past the last value pushed to the stack, and so as the stack grows `SP` increases, limited only by the width of register used to store it (16 bits) and the ability to grow the processes ram file in `/tmp`. Note however that for basic stack usage programs generally do not require accessing or modifying `r6` directly at all.

Saving and restoring values can be achieved by using pairs of the `push8`/`pop8` or `push16`/`pop16` instructions, taking great care that they are always used in pairs and in the correct order when placing many values on the stack. This can be useful when calling a function to protect any registers which contain important values by pushing them before the `call` instruction, and popping them back after.

```asm
; protecting registers example
push8 r0 ; push lower 8 bits of r0, using 1 byte of stack
push16 r1 ; push all of r1, using 2 bytes of stack
call func
pop16 r1 ; pop in reverse order
pop8 r0
```

We have talked about calling functions, but not how to create them or how calling actually works. Functions are defined simply by creating a label - used to identify and call the function - and are terminated by the first `ret` instruction encountered. Arguments are generally passed in registers where possible (although the stack could be used if required), and the return value, if any, is placed into `r0`.

```asm
; r0=square(x=r0) - take x from r0 and square it (compute x*x), returning result in r0
label square
mul r0 r0 r0
ret

...
mov r0 3
call square
; r0 now contains 9
...

```

A more advanced use of the stack is using it to store automatic variables, especially if their length is unknown at compile time, such as file paths. The general idea is to copy the variable's value/data into memory, starting at the address in `r6`, increasing `r6` by the size of the value/data first so that it does not get overwritten (by e.g. an interrupt firing mid-copy). The address of the variable is the value of `r6` before incrementing, which can be stored somewhere or computed when required. When the variable should go out of scope, the stack can be decremented to restore it.

# Signals and Signal Handlers
Signals provide a basic mechanism for IPC (inter-process communication). When a signal is sent to a process the kernel checks if the process has previously registered a handler for the signal in question, and if it has the kernel will 'call' this handler, otherwise the signal will be ignored.

Invoking signals is straight forward - see the `signal` system call

It is not so important how the kernel actually calls signal handlers, but it is worth noting that if you are using them then at any moment (technically between any two instructions, or during a long system call) the flow of execution might jump to the handler, with the original IP value stored on the stack for when the handler later returns. When this happens it is up to the handler to protect any registers it uses (the stack can be used for this) so that on return their values are as they were when the signal handler was called. It can also be necessary in some cases to use `locks` to ensure *standard* code and handler code do not contain race-conditions - see the shell implementation `sh.s` for an example of this (using the `thread.s` threading library).

```asm
; signal handler example - suicide handler to exit

label suicideHandler
mov r0 0
mov r1 1
syscall
```

The above example is about a simple as a useful handler can be. Note that it does not attempt to protect any registers nor does it execute `ret` as the final instruction. This is because the process will be terminated as soon as the syscall in invoked. The example below is perhaps more typical.

```asm
; signal handler example 2 - interrupt handler to stop long loop

ab stopFlag 1

; set stopFlag to false (note we have to do this before registering the handler to avoid a race-condition)
mov r0 stopFlag
mov r1 0
store8 r0 r1

; register handler
mov r0 1024 ; register signal handler
mov r1 0 ; interrupt signal id
mov r2 interruptHandler
syscall

; 'infinite' loop
label loopstart
; ... loop logic goes here
mov r0 stopFlag
load8 r1 r0 ; load stopFlag value into r1
cmp r1 r1 r1
skipneqz r1 ; if stopFlag is true skip over the jump back to the start
jmp loopstart

; exit
mov r0 0
mov r1 0
syscall

; interrupt handler
label interruptHandler
; protect r0 and r1
push8 r0
push8 r1
; set stopFlag=true
mov r0 stopFlag
mov r1 1
store8 r0 r1
; restore r0 and r1
pop8 r1
pop8 r0
ret

```

# Debugging
If your program can run under the emulator then there are various options which can be passed to help debug programs.

```
$ ./bin/emulator
Usage: aosf-emu [--infosyscalls] [--infoinstructions] [--infostate] [--slow] [--passonexitstatus] [--count] [--profile FILE] inputfile [inputargs ...]
```

* ``--count`` - At exit, prints the number of instructions executed (and skipped) to stderr - a handy speed metric.
* ``--profile FILE`` - At exit, writes each executed instruction's address and how many times it ran (``ADDR COUNT``, hex and decimal) to FILE, for finding hot spots (compare with the disassembler's output).

* ``--infosyscalls`` - Will print information about every system-call made along with any arguments and return value. This is useful for monitoring file IO for example.
* ``--infoinstructions`` - Prints each instruction as it is executed, similarly to how the disassembler would show it, but with most values such as registers filled in.
* ``--infostate`` - Prints info of process state every instruction, mainly containing the register values.
* ``--slow`` - Delays between instructions which is useful for visually inspecting how values change in registers and how the program flows in real time.
