[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)
# Overview
Included in the main repository are a collection of tools to ease development.

* assembler - takes assembly file, along with any includes, and outputs bytecode. Supports most genuine instructions and adds some of its own such as defines, labels, skipLT etc.
* disassembler - takes a bytecode file from its first argument and outputs disassembled info, one instruction per line, to stdout
* emulator - a basic emulator for bytecode programs, though far from a full virtual machine (no forking for example). Programs are started as if they were run by the shell - so e.g. ``stdin`` & ``stdout`` are set up correctly already.
* minifsbuilder - takes a directory and creates a minifs volume representing all of the files within the directory (either as a c-header or a flat file). Used by the builder to assemble the virtual file system before flashing to the Arduino.

Note: these all run on a standard PC, not from within the ArduinoOS itself.
