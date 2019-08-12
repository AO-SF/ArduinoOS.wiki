[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a follow-up guide to [Writing User Space Programs](https://github.com/AO-SF/ArduinoOS/wiki/Writing-User-Space-Programs), giving more information and showing more advanced techniques, along with more examples.

# Requirements
* Ensure you have completed and are comfortable with part 1 - [Writing User Space Programs](https://github.com/AO-SF/ArduinoOS/wiki/Writing-User-Space-Programs).

# Assembler Instructions
Most bytecode instructions (see [here](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language#Instructions) for a list) are mapped one-to-one with assembly instructions - such as ``add``, ``cmp``, ``load8``, ``nop`` and ``syscall`` - and can be used as expected. However, to make programming easier the assembler also provides various *pseudo* instructions, each of which may require several bytecode instructions in the final executable.

An example of such an instruction is `ret` which is actually compiled to a pop16 instruction to pop the return address of the stack into the IP register (instruction pointer register - see [here](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language#Registers)). Another example is `mov` which can actually end up being `set4`, `set8`, `set16` or `or` (the latter used to copy one register to another).

# Flow Control
TODO

# Invoking System Calls (syscalls)
TODO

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
