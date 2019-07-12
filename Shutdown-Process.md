[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
Below is a rough outline of the shutdown process:

* The process starts with the user running ``/bin/shutdown``, which invokes the shutdown system call.
* The kernel receives the system call and sends the ``suicide`` signal to all processes except init, and then waits for this to complete. If any processes take too long, they are forcibly killed.
* Once all processes (except init) have quit, the kernel then sends the suicide signal to init itself.
* init handles this ``suicide`` signal and runs the script at ``/etc/shutdown``, which currently unmounts the user's home directory.
* init then kills itself, or is killed manually if it takes too long.
* Finally the kernel unmounts any file system volumes still mounted, and halts.
