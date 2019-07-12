[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
Below is a rough outline of the boot process:

* early kernel initialisation - connecting to Serial on the Arduino, allocating space for ``/tmp``, etc.
* kernel initialises virtual file system - adds overall structure via virtual directories (adding e.g. ``/`` and ``/dev``), as well as adding particular files/volumes such as the device files (EEPROM and ``/dev/ttyS0`` included), all of the read-only volumes such as ``/bin``, ``/usr/bin``, ``/lib`` and ``/man``
* kernel starts the process manager, and adds ``/bin/init`` as the first process
* kernel then enters 'main loop', and we enter user space via init
* init forks itself immediately and the parent hangs forever to keep claim on pid=0, while the child execs /etc/startup
* ``/etc/startup`` mounts ``/dev/eeprom`` to ``/home`` to give the user non-volatile storage
* init then drops into a shell at ``/bin/sh``, at which point booting is complete
