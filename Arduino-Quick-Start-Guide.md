[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a basic guide on compiling and using the Arduino OS with Arduino hardware. It is recommended that you first try the PC emulator to ensure everything is working correctly - see [PC Quick Start Guide](https://github.com/AO-SF/ArduinoOS/wiki/PC20Quick%20Start%20Guide).

# Requirements
* Ensure you have obtained the source repository as explained [here](https://github.com/AO-SF/ArduinoOS/wiki/Downloading), and ideally have completed the [PC Quick Start Guide](https://github.com/AO-SF/ArduinoOS/wiki/PC20Quick%20Start%20Guide).
* An Arduino Mega 2560 and USB cable to connect to PC.

# Compiling
* From the project's root directory, run ``make clean``, ``make arduino`` followed by ``make install``. This will compile all tools (such as the assembler), create a mockup of the [VFS](https://github.com/AO-SF/ArduinoOS/wiki/Virtual%20File%20System) and convert parts of it to various images, before finally compiling the kernel and preparing the EEPROM data.
* With an Arduino Mega connected to ``/dev/ttyACM0``, run ``make upload`` to flash the kernel and EEPROM images to it. Note that your board may be represented by a different device file in practice and so the root Makefile may need modifying (use the Arduino IDE to determine it if necessary).

# Running
* When running on actual hardware, the kernel initially connects ``/dev/ttyS0`` in the VFS to the boards first hardware serial connection (BAUD 115200, set by ``SERIALBAUD`` in ``src/kernel/Makefile``). This allows using a terminal emulator such as ``screen`` to communicate with the board. Try ``screen /dev/ttyACM0 115200`` (you may need to reset the board after doing this by pressing the on-board reset button).
* You should now be faced with a shell prompt as in the PC guide. All of the same commands and programs are available, but some such as ``/home/blink`` are much more interesting on real hardware, as are ``/usr/bin/getpin`` and ``/usr/bin/setpin``.
* Note that as ``/home`` and ``/etc`` are stored in the chips EEPROM memory, they are persistent between reboots and so the files contained within them are persistent also.