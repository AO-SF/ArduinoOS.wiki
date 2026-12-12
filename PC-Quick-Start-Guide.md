[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a basic guide on compiling and using the Arduino OS in emulation mode on a standard PC. See [Arduino Quick Start Guide](https://github.com/AO-SF/ArduinoOS/wiki/Arduino%20Quick%20Start%20Guide) for instructions on doing the same but with actual Arduino hardware.

# Requirements
Ensure you have obtained the source repository as explained [here](https://github.com/AO-SF/ArduinoOS/wiki/Downloading).

# Compiling
From the project's root directory, run ``make clean``, ``make pc`` followed by ``make install`. This will compile all tools (such as the assembler), create a mockup of the [VFS](https://github.com/AO-SF/ArduinoOS/wiki/Virtual%20File%20System) and convert parts of it to various images, before finally compiling the kernel and preparing the EEPROM data.

# Running
* Run ``./bin/kernel`` to start the kernel and the boot process. While running on a PC, ``/dev/ttyS0`` is connected to the host's ``stdin``/``stdout`` streams, allowing one to interact with the shell that you are dropped into after booting.
* You should now be presented with a shell prompt along the lines of ``/bin$``. From here you can use the usual commands to navigate such as ``ls`` and ``cd``. Most executables are stored in ``/bin`` and ``/usr/bin``, but there are also some examples in ``/home``.
* Information on programs available can be found in the man pages, try running e.g. ``man 1 mount``, or inspecting the ``/usr/man`` directories.
* The kernel accepts some options: ``--Winfo`` for a more verbose kernel log (written to ``kernel.log``), ``--mountfile /media/x HOSTFILE`` to make a file from the host available read-only inside the OS (handy for running a freshly assembled program, or mounting a FAT disk image), and ``--mountfilerw`` which does the same but writable.
* ``make test`` (after ``make pc``) runs the regression tests in ``tests/``.
* To shutdown and terminate the host process, run the ``shutdown`` utility. Note: this can take a while to complete if there are processes refusing to end quickly.

Example session:
```
/bin$ ls
unmount pwd kill truncate sh ls yes false cat sleep true tty init cp signal echo file mount shutdown rm
/bin$ echo Hello world!
Hello world!
/bin$ ls /usr/bin
uptime setpin factor spiinfo hexdump spidereg reset kloglevel burn hash lsof spisdmnt spireg man time ps getpin
/bin$ uptime
43s
/bin$ cd
/home$ ls
blinkfast bomb test.sh blink tree fib
/home$ time fib
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765, 10946, 17711, 28657, 46368
took: 0s
/home$ cat test.sh
#!/bin/sh
echo moving to home...
cd
echo timing ls...
time ls
echo exiting...
exit
/home$ blinkfast &
/home$ sleep 100 &
/home$ ps
  PID  %CPU   RAM    STATE COMMAND
00000 00000 00102  waiting /bin/init
00001 00006 00435  waiting /bin/sh
00002 00085 00176   active /home/blinkfast
00003 00004 00171  waiting /bin/sleep
00004 00003 00291   active /usr/bin/ps
/home$ lsof
00001 /bin/sh 00057 /dev/ttyS0
00001 /bin/sh 00056 /dev/ttyS0
00002 /home/blinkfast 00052 /dev/pin15
/home$ kill 3
/home$ ps
  PID  %CPU   RAM    STATE COMMAND
00000 00000 00102  waiting /bin/init
00001 00001 00435  waiting /bin/sh
00002 00097 00176   active /home/blinkfast
00003 00000 00291   active /usr/bin/ps
/home$ kill 2
/home$ lsof
00001 /bin/sh 00057 /dev/ttyS0
00001 /bin/sh 00056 /dev/ttyS0
/home$ shutdown
```
