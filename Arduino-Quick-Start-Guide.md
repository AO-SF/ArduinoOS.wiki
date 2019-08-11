[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a basic guide on compiling and using the Arduino OS with Arduino hardware. It is recommended that you first try the PC emulator to ensure everything is working correctly - see [PC Quick Start Guide](https://github.com/AO-SF/ArduinoOS/wiki/PC20Quick%20Start%20Guide).

# Requirements
* First ensure you have obtained the source repository as explained [here](https://github.com/AO-SF/ArduinoOS/wiki/Downloading), and have completed the [PC Quick Start Guide](https://github.com/AO-SF/ArduinoOS/wiki/PC20Quick%20Start%20Guide).
* An Arduino Mega 2560

# Compiling
* From the project's root directory, run ``make clean`` followed by ``make arduino``. This will compile all tools (such as the assembler), create a mockup of the VFS and convert parts of it to various images, before finally compiling the kernel and preparing the EEPROM data.
* With an Arduino Mega connected to ``/dev/ttyACM0``, run ``make upload`` to flash the kernel and EEPROM images to it. Note that your board may be represented by a different device file in practice and so the root Makefile may need modifying (use the Arduino IDE to determine it if necessary).
