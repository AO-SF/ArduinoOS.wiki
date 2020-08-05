[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

A brief list of user space programs/utilities installed by default. For more information see `/usr/man/1` directory [here](https://github.com/AO-SF/ArduinoOS/tree/master/src/userspace/man/1).

# Overview

| Program | Description |
|---------|-------------|
| /bin/cat | Print contents of a file |
| /bin/cp | Copy a file |
| /bin/date | Prints current date and time in DD/MM/YY HH:MM:SS format
| /bin/echo | Print arguments |
| /bin/false | Exits immediately with failure |
| /bin/init | First program to run |
| /bin/kill | Kill a process |
| /bin/ls | List files in a directory |
| /bin/mount | Mount a volume |
| /bin/pwd | Prints the present working directory |
| /bin/remount | Acts as an atomic unmount and mount while also copying over the files/contents. |
| /bin/rm | Delete a file/directory |
| /bin/sh | Shell (see below) |
| /bin/shutdown | Initiate system shutdown |
| /bin/signal | Send a signal to a process |
| /bin/sleep | Sleep for given number of seconds |
| /bin/true | Exits immediately with success |
| /bin/truncate | Truncate files |
| /bin/tty | Returns path of the current TTY |
| /bin/unmount | Unmount a volume |
| /bin/yes | Print a string repeatedly |
| /etc/shutdown | Script which is ran when the system is shutting down |
| /etc/startup | Script which is ran when the system is starting up |
| /home/blink | Flash the arduino LED |
| /home/blinkfast | Optimised version of blink |
| /home/bomb | A fork bomb |
| /home/fib | Print the Fibonacci numbers |
| /home/test.sh | A simple test shell script |
| /home/tree | Print whole file/directory tree |
| /usr/bin/burn | Uses 100% CPU |
| /usr/bin/dht22read | Prints last read temperature and humidity for a DHT22 registered HW device. |
| /usr/bin/factor | Factor numbers |
| /usr/bin/fdisk | Print disk partition table info |
| /usr/bin/getpin | Read from one of the Arduino pins |
| /usr/bin/hash | Hash a file |
| /usr/bin/hexdump | Print contents of a file in hex/base 16. |
| /usr/bin/hwdereg | Deregister existing HW device |
| /usr/bin/hwinfo | Print info on all HW devices |
| /usr/bin/hwkeypadmnt | Using a HW device registered as a keypad, mount to a character device file. |
| /usr/bin/hwreg | Register new HW device |
| /usr/bin/hwsdmnt | Using a HW device registered as an SD card reader, mount a card. |
| /usr/bin/kloglevel | Get/set kernel logging level |
| /usr/bin/lsof | For each process list all open files and their fds. |
| /usr/bin/man | Man page reader |
| /usr/bin/ps | Shows a list of running processes and their CPU usage |
| /usr/bin/reset | Reset terminal settings |
| /usr/bin/setpin | Write to one of the Arduino pins |
| /usr/bin/time | Time running a program |
| /usr/bin/uptime | Print time since system boot |
| /usr/bin/watch | Run a command repeatedly with a delay |
| /usr/games/sokoban | A 2D ascii art based game |

# Shell
The shell is currently quite basic but supports the ``cd`` and ``exit`` built-ins and can run scripts or interactively. It can invoke programs/scripts from the current directory or from any in the PATH environment variable. Paths can be absolute, e.g. ``/bin/echo``, or relative, e.g. ``./echo`` or ``../home/tree``. Commands can be ran in the background by appending an ``&`` character to the end, e.g. ``burn &`` (kill later by using ``ps`` and ``kill`` utilities). Comments are supported via ``#``.
