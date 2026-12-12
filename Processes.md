[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
Processes represent the programs currently executing. The kernel supports running many such processes at once via preemptive multitasking. In addition, while many programs exist in read-only locations such as ``/bin``, the kernel is perfectly capable of running programs created in writable directies after OS installation. This can be achieved on an Arduinos because programs are not written in AVR machine code (like the kernel itself), but instead in a custom bytecode format, allowing them to be interpreted.

Said code would generally be stored in ``/home`` or ``/bin``, and so could be read-only. Therefore the state for each process - such as the current instruction pointer, registers, global variables, the stack and the heap - must exist elsewhere, where it can be modified. This is achieved by attempting to create a 'working file' for each process as it begins. This file is created in ``/tmp`` with RW mode. This allows switching which process is currently running without having to move anything in memory. Each process has a single file, ``/tmp/procN`` (where N is the pid), holding the process state (registers, open file descriptors, signal handlers), then its environment (arguments, working directory and PATH), then its RAM, which grows on demand as the process writes to it.

When ``/tmp`` is in the kernel's RAM pool (the default) the kernel reads and writes process memory directly rather than through the file system, which is much faster. If ``/tmp`` is remounted onto other storage (e.g. a file on an SD card, to give processes more room) everything still works, just more slowly.

Up to 16 processes can exist at once, though in practice the free space in the 2.5kb ``/tmp`` usually limits this further.

The interpreter (implemented in procman kernel module) provides all of the standard register, ALU and flow control instructions, as well as a syscall instruction. It handles multi-threading by running each process for some number of instructions before moving onto the next one. See [Bytecode Language](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language) for more information.
