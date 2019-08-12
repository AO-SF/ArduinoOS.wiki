[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a follow-up guide to [Writing User Space Programs](https://github.com/AO-SF/ArduinoOS/wiki/Writing-User-Space-Programs), giving more information and showing more advanced techniques, along with more examples.

# Requirements
* Ensure you have completed and are comfortable with part 1 - [Writing User Space Programs](https://github.com/AO-SF/ArduinoOS/wiki/Writing-User-Space-Programs).

# Assembler Instructions
Most bytecode instructions (see [here](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language#Instructions) for a list) are mapped one-to-one with assembly instructions - such as ``add``, ``cmp``, ``load8``, ``nop`` and ``syscall`` - and can be used as expected. However, to make programming easier the assembler also provides various *pseudo* instructions, each of which may require several bytecode instructions in the final executable.

An example of such an instruction is `ret` which is actually compiled to a pop16 instruction to pop the return address of the stack into the IP register (instruction pointer register - see [here](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language#Registers)). Another example is `mov` which can actually end up being `set4`, `set8`, `set16` or `or` (the latter used to copy one register to another).

# Flow Control
While there are no explicit *if* or *loop* constructs in either bytecode or assembly, the assembler does support labels and adds a `jmp` instruction, allowing jumps to known locations. When compiled this is simply converted into a `set4`/`set8`/`set16` instruction with the IP register as the destination and the correct address as the constant.

```
; label and jmp example - infinite loop
label loopstart
jmp loopstart
```

The affect whether or not a program actually jumps it is common to use the `cmp` instruction, followed by one of the `skipX` family of pseudo assembly instructions, followed finally by a `jmp`. The first instruction compares two registers (or one register with zero) and produces a bitset with information of the result of various comparisons (such as ``opA<opB``). The second takes this bitset and inspects one of the bits - which one depends on which version of `skipX` is used (such as ``skiplt`` for the bit representing the less-than comparison result) - and if the bit is set the next instruction is skipped. This essentially means that if the condition is true we will skip over the `jmp` and ignore it, continuing execution beyond it, and if the condition is false we will execute the `jmp` and start executing alternative code.

The `call` and `ret` instructions also affect flow control - they are described in the [Functions and the Stack](#Functions-and-the-Stack) section below.

# Invoking System Calls (syscalls)
System calls are used to interface with the kernel and provide extra functionality to user space processes. Uses include accessing the file system and controlling processes. The ``syscall`` instruction invokes a system call, taking the call id in register `r0` to identify which operation to perform, followed by any arguments in registers `r1` through `r4`, and placing any return value into `r0`.

Most system calls are essential as otherwise there would be no way to achieve the same affect in user space. However, there are a group of calls which exist only as to provide faster, native versions of logic which could otherwise be implemented in bytecode. ``memmove`` and ``strchr`` are examples of these. While it is recommended to use these for speed, it is usually best to use the asm standard library functions which will invoke these calls for you, such as ``strlen`` from ``lib/std/str/strlen.s`` which uses the `strchrnul` call internally. 

See [System Calls](https://github.com/AO-SF/ArduinoOS/wiki/System-Calls) for a full list of such calls and their arguments.

# Functions and the Stack
TODO

* general stack overview, push/pop instructions
* writing and calling functions
* using push/pop to protect regs during function calls
* using stack pointer to create local space for variables (same as c automatic variables, check this is correct terminology)

# Allocations and Constants
TODO

# Debugging
TODO

*using emulator with various --info options and even --slow
