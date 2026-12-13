[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)
# Overview
Included in the main repository are a collection of tools to ease development.

# Assembler
Takes an assembly file and outputs assembled bytecode. Supports most genuine instructions and adds some of its own such as defines, labels, skipLT etc.

```
Usage: aosf-asm [--verbose] [-Iincludepath] inputfile outputfile
```

# Disassembler
Takes an assembled bytecode file from its first argument and outputs disassembled info, one instruction per line, to stdout. If a profile is given - from ``aosf-emu --profile FILE`` or the kernel's ``--profile`` option (which writes ``profile.TIME.PROGRAM.PID`` files) - each instruction also shows how many times it was executed.

```
Usage: aosf-disassembler inputfile [profilefile]
```

# Emulator
A basic emulator for bytecode programs which is much more lightweight than the kernel running in emulation mode. It is however far from a full virtual machine (many syscalls such as fork will fail, for example), but it provides a faster and easier way to develop basic programs.

Programs are started as if they were run by the shell - so e.g. ``stdin`` & ``stdout`` are set up correctly already. Files are the host's: ``open``, ``openat``, ``read``, ``write``, ``readline``, ``resizefile``, ``getfilelen``, ``fileexists``, ``isdir``, ``delete``, ``append`` and their 32 bit versions work on host paths (relative ones being relative to the emulator's working directory), so e.g. ``aosf-emu bin/wc somefile`` or editing a file with ``ed`` work.

``--count`` prints how many instructions were executed, and ``--profile FILE`` writes how many times each instruction was executed (for ``aosf-disassembler``).

The monotonic time syscalls normally give real time since the emulator started. With ``--board-clock`` they instead give the time the program would have taken on an Arduino Mega, estimated from each instruction's cost as measured on a board (within a few percent for CPU-bound programs such as a chess engine's search; I/O syscalls are not modelled, so programs doing a lot of I/O would take longer on a board). ``--us-per-instruction N`` does the same with a flat N microseconds per instruction.

```
Usage: aosf-emu [--infosyscalls] [--infoinstructions] [--infostate] [--slow] [--passonexitstatus] [--count] [--profile FILE] [--board-clock] [--us-per-instruction N] inputfile [inputargs ...]
```

# MiniFs Builder
Takes a directory and creates a MiniFs volume representing all of the files within the directory (either as a c-header or a flat file). Used by the builder script to assemble the virtual file system before flashing to the Arduino.

```
usage: aosf-minifsbuilder [--size=SIZE] -fOUTPUTFORMAT srcdir volumename destdir
```