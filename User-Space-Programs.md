[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

A brief list of user space programs/utilities installed by default. For more information see `/usr/man/1` directory [here](https://github.com/AO-SF/ArduinoOS/tree/master/src/userspace/man/1).

# Overview

| Program | Description |
|---------|-------------|
| /bin/cat | Print contents of files (or stdin) |
| /bin/clear | Clear the terminal screen |
| /bin/cp | Copy a file (into a directory if given one) |
| /bin/df | Show size and free space of volumes (``-a`` includes read-only ones) |
| /bin/echo | Print arguments (``-n``: no newline) |
| /bin/false | Exits immediately with failure |
| /bin/init | First program to run |
| /bin/kill | Kill a process |
| /bin/ls | List files in a directory (``-l``: with type and size; one name per line into a file or pipe) |
| /bin/mkdir | Make directories (FAT volumes only) |
| /bin/mount | Mount a volume |
| /bin/mv | Move/rename a file (renames within a volume - and can move directories on FAT - otherwise copies then deletes the original) |
| /bin/pwd | Prints the present working directory |
| /bin/remount | Acts as an atomic unmount and mount while also copying over the files/contents. |
| /bin/rm | Delete files/directories |
| /bin/sh | Shell (see below) |
| /bin/shutdown | Initiate system shutdown |
| /bin/signal | Send a signal to a process |
| /bin/size | Print a file's size in a human readable format |
| /bin/sleep | Sleep for given number of seconds |
| /bin/test | Check a condition for scripts: ``-e``/``-f``/``-d`` FILE, ``-n``/``-z`` STRING, ``=``/``!=``, ``-eq``/``-lt`` etc., ``!`` |
| /bin/touch | Create empty files |
| /bin/true | Exits immediately with success |
| /bin/truncate | Truncate files |
| /bin/tty | Returns path of the current TTY |
| /bin/unmount | Unmount a volume |
| /bin/which | Show the path a command would run from |
| /bin/yes | Print a string repeatedly |
| /etc/shutdown | Script which is ran when the system is shutting down |
| /etc/startup | Script which is ran when the system is starting up |
| /home/blink | Flash the arduino LED |
| /home/blink.sh | Script version of blink |
| /home/blinkonce.sh | Flash the arduino LED once |
| /home/bomb | A fork bomb |
| /home/fib | Print the Fibonacci numbers |
| /home/pipetest | Test program for pipes |
| /usr/bin/burn | Uses 100% CPU |
| /usr/bin/date | Prints current date and time in DD/MM/YY HH:MM:SS format |
| /usr/bin/dht22read | Prints last read temperature and humidity for a DHT22 registered HW device. |
| /usr/bin/ed | Line editor, a subset of the standard Unix ``ed`` which changes the file in place (see ``man 1 ed``). |
| /usr/bin/factor | Factor numbers |
| /usr/bin/fdisk | Print disk partition table info |
| /usr/bin/getpin | Read from one of the Arduino pins |
| /usr/bin/grep | Print lines of files (or stdin) containing a given string (plain string matching, not regular expressions; ``-i -v -c -n``) |
| /usr/bin/hash | Hash a file |
| /usr/bin/head | Print the first lines of a file (or stdin), e.g. ``head -n 5 FILE`` |
| /usr/bin/hexdump | Print contents of a file in hex/base 16. |
| /usr/bin/hwdereg | Deregister existing HW device |
| /usr/bin/hwinfo | Print info on all HW devices |
| /usr/bin/hwkeypadmnt | Using a HW device registered as a keypad, mount to a character device file. |
| /usr/bin/hwreg | Register new HW device |
| /usr/bin/wifi | Join a WiFi network with an ATWINC1500 module, or show its status |
| /usr/bin/httpd | Web server: serves files from a directory with an ATWINC1500 module |
| /usr/bin/telnetd | Remote shell with a password, using an ATWINC1500 module (unencrypted) |
| /usr/bin/httpget | Fetch a web page over HTTP with an ATWINC1500 module, printing its body |
| /usr/bin/ping | Ping a host with an ATWINC1500 module |
| /usr/bin/udp | Send lines as UDP datagrams with an ATWINC1500 module, printing any replies |
| /usr/bin/tcp | Make a TCP connection with an ATWINC1500 module, sending stdin and printing the reply |
| /usr/bin/hwsdmnt | Using a HW device registered as an SD card reader, mount a card. |
| /usr/bin/sdmount | Register an SD card reader and mount the card's first partition at ``/media/sd`` (e.g. ``sdmount 0 D26 D28 D29 D30``). |
| /usr/bin/kloglevel | Get/set kernel logging level |
| /usr/bin/lsof | For each process list all open files and their fds. |
| /usr/bin/man | Man page reader |
| /usr/bin/ps | Shows a list of running processes and their CPU usage |
| /usr/bin/reset | Reset terminal settings |
| /usr/bin/setpin | Write to one of the Arduino pins |
| /usr/bin/time | Time running a program |
| /usr/bin/tree | Print whole file/directory tree |
| /usr/bin/uptime | Print time since system boot |
| /usr/bin/watch | Run a command repeatedly with a delay |
| /usr/bin/wc | Count lines, words and bytes in files (or stdin; ``-l -w -c``) |
| /usr/datalogger/sample | Logs DHT22 sensor readings to an SD card |
| /usr/datalogger/view | Prints readings logged by sample |
| /usr/games/highlow | A number guessing game |
| /usr/games/sokoban | A 2D ascii art based game |

# Shell
The shell supports the ``cd`` and ``exit [N]`` built-ins and can run scripts or interactively. It can invoke programs/scripts from the current directory or from any in the PATH environment variable. Paths can be absolute, e.g. ``/bin/echo``, or relative, e.g. ``./echo`` or ``../home/fib``. Comments are supported via ``#``, and lines longer than 127 characters are rejected.

* Commands can be ran in the background by appending an ``&`` character to the end, e.g. ``burn &`` (kill later by using ``ps`` and ``kill`` utilities).
* Two commands can be joined with a pipe, e.g. ``ls /usr/bin | grep hw``, so that the first command's output becomes the second's input. Only one ``|`` per line is supported. The second command sees end of file once the first exits, and if the second exits first then the first's writes fail (so e.g. ``yes | head -n 3`` finishes). Pressing ctrl+c stops both commands.
* A command's input can be read from a file with ``< FILE``, and its output written to a file with ``> FILE`` (creating or emptying it first) or ``>> FILE`` (appending), e.g. ``ls /bin > /media/sd/list.txt``. Redirections go after the command's arguments. With a pipe, ``<`` applies to the first command and ``>`` to the second, e.g. ``grep x < in | head > out``.
* Several commands can go on one line separated by ``;`` (run in turn), ``&&`` (run the next only if the previous succeeded) or ``||`` (only if it failed), e.g. ``test -d /media/sd || sdmount 0 D26 D28 D29 D30``. ``$?`` is the last command's exit status.
* Single or double quotes group words into one argument and stop special characters being special, e.g. ``grep "a b; c" file``.
* A word containing ``*`` is replaced by the matching file names, e.g. ``rm /tmp/*.txt`` (only in the part after the last ``/``).
* Lines starting ``if COMMAND`` ... ``else`` ... ``fi`` run their block depending on COMMAND's exit status, and in scripts ``while COMMAND`` ... ``done`` loops (nested up to 3 deep). Each keyword goes at the start of its own line.
* Scripts receive their arguments as ``$1`` to ``$9``.
* When typing, the up arrow key brings back the previous line.

As every process's memory lives in the 2.5 KB ``/tmp``, a script can only run small commands while it and the interactive shell are both running.
