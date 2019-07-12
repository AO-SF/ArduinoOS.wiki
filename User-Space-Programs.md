[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview

| Program | Description |
|---------|-------------|
| /usr/bin/ps | Shows a list of running processes and their CPU usage |
| /usr/bin/getpin | Read from one of the Arduino pins |
| /usr/bin/reset | Reset terminal settings |
| /usr/bin/man | Man page reader |
| /usr/bin/factor | Factor numbers |
| /usr/bin/hash | Hash a file |
| /usr/bin/uptime | Print time since system boot |
| /usr/bin/time | Time running a program |
| /usr/bin/burn | Uses 100% CPU |
| /usr/bin/setpin | Write to one of the Arduino pins |
| /usr/games/sokoban | A 2D ascii art based game |
| /bin/rm | Delete a file/directory |
| /bin/kill | Kill a process |
| /bin/shutdown | Initiate system shutdown |
| /bin/signal | Send a signal to a process |
| /bin/unmount | Unmount a volume |
| /bin/echo | Print arguments |
| /bin/truncate | Truncate files |
| /bin/sh | Shell (see below) |
| /bin/pwd | Prints the present working directory |
| /bin/mount | Mount a volume |
| /bin/yes | Print a string repeatedly |
| /bin/cat | Print contents of a file |
| /bin/false | Exits immediately with failure |
| /bin/sleep | Sleep for given number of seconds |
| /bin/ls | List files in a directory |
| /bin/tty | Returns path of the current TTY |
| /bin/init | First program to run |
| /bin/cp | Copy a file |
| /bin/true | Exits immediately with success |
| /etc/shutdown | Script which is ran when the system is shutting down |
| /etc/startup | Script which is ran when the system is starting up |
| /home/fib 414b | Print the Fibonacci numbers |
| /home/bomb 7b | A fork bomb |
| /home/tree 765b | Print whole file/directory tree |
| /home/blinkfast 357b | Optimised version of blink |
| /home/blink 368b | Flash the arduino LED |
| /home/test.sh 83b | A simple test shell script |

# Shell
The shell is currently quite basic but supports the ``cd`` and ``exit`` built-ins and can run scripts or interactively. It can invoke programs/scripts from the current directory or from any in the PATH environment variable. Paths can be absolute, e.g. ``/bin/echo``, or relative, e.g. ``./echo`` or ``../home/tree``. Commands can be ran in the background by appending an ``&`` character to the end, e.g. ``burn &`` (kill later by using ``ps`` and ``kill`` utilities). Comments are supported via ``#``.
