[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a guide on writing new programs to run in user space.

# Requirements
* Ensure you have obtained the source repository as explained [here](https://github.com/AO-SF/ArduinoOS/wiki/Downloading), and have compiled all tools as described in the [PC Quick Start Guide](https://github.com/AO-SF/ArduinoOS/wiki/PC20Quick%20Start%20Guide).

# Bytecode and Assembly Languages
In final 'machine code' form, all user space programs use a custom format know as the 'bytecode language'. This is a RISC style instruction set, prefering to use data in registers with separate load/store instructions to access RAM. See [Bytecode Language](https://github.com/AO-SF/ArduinoOS/wiki/Bytecode-Language) for more information.

However while very compact, the Bytecode representation is very difficult to program in, and so an assembly language and assembler have been developed. In addition, a disassembler has also been written to help inspect and verify the assembler's output. These can be invoked by running ``./bin/assembler`` and ``./bin/disassembler``.

# Hello World!
The following example shows how one would use the assembly language, along with the its standard library, to write a basic program which outputs 'Hello world!'.

```
; helloworld.s - basic assembly example

; include standard library files we need for puts0 and exit calls
requireend lib/std/io/fput.s
requireend lib/std/proc/exit.s

; define our message (as a constant)
db msg 'Hello world!\n',0

; print msg to stdout
mov r0 msg
call puts0

; exit
mov r0 0
call exit

```

This can be assembled by running ``./bin/assembler helloworld.s helloworld``, producing the ``helloworld`` output executable.