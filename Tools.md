[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)
# Overview
Included in the main repository are a collection of tools to ease development.

# Assembler
Takes assembly file, along with any includes, and outputs assembled bytecode. Supports most genuine instructions and adds some of its own such as defines, labels, skipLT etc.

```
Usage: ./bin/assembler [--verbose] [-Iincludepath] inputfile outputfile
```

# Disassembler
Takes an assembled bytecode file from its first argument and outputs disassembled info, one instruction per line, to stdout.

```
Usage: ./bin/disassembler inputfile
```

# Emulator
A basic emulator for bytecode programs which is much more lightweight than the kernel running in emulation mode. It is however far from a full virtual machine (most syscalls such as fork will fail, for example), but it provides a faster and easier way to develop basic programs.

Programs are started as if they were run by the shell - so e.g. ``stdin`` & ``stdout`` are set up correctly already.

```
Usage: ./bin/emulator [--infosyscalls] [--infoinstructions] [--infostate] [--slow] [--passonexitstatus] inputfile [inputargs ...]
```

# MiniFs Builder
Takes a directory and creates a MiniFs volume representing all of the files within the directory (either as a c-header or a flat file). Used by the builder script to assemble the virtual file system before flashing to the Arduino.

```
usage: ./bin/minifsbuilder [--size=SIZE] -fOUTPUTFORMAT srcdir volumename destdir
```