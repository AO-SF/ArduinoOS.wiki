[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
The Virtual File System provides a consistent way for both kernel space and user space to access various storage locations and devices. It is based heavily on the Linux VFS, presenting both real storage devices and virtual software/hardware devices as files/directories all contained within ``/`` - also known as the root directory.

In the kernel this is mainly implemented by ``kernelfs.c``, which provides all of the usual file/directory functions such as open/close and read/write. It also provides mechanisms for kernel space to register virtual device files, which includes mounting new volumes.

User space accesses the VFS via a syscall based API, including calls such as ``open`` and ``write`` (see [System Calls](https://github.com/AO-SF/ArduinoOS/wiki/System%20Calls) for more information). However most programs will want to use the standard library wrappers (as described in [Libraries](https://github.com/AO-SF/ArduinoOS/wiki/User-Space-Libraries)). There are also user space utilities to do things such as create/delete files and mount/unmount volumes (see [Programs/Utilities](https://github.com/AO-SF/ArduinoOS/wiki/User-Space-Programs)).

# Structure
* `/` - root
* `/bin` - contains essential utilities such as ``true``, ``sh``, ``cat``, stored in read-only PROGMEM formatted as a 'MiniFs'. For a full list see [Programs/Utilities](https://github.com/AO-SF/ArduinoOS/wiki/User-Space-Programs).
* `/dev` - contains special device files such as ``/dev/null``. These are implemented in software. See [virtual devices files](#Virtual-Device-Files) for more information.
* `/etc` - space for configuration files, 1kb, stored in EEPROM formatted as a 'MiniFs'.
    * `/etc/startup` - ran by ``init`` on startup before it drops into a shell. Currently implemented as a shell script which mounts a the user's home directory from the EEPROM virtual device file. Also see [Boot Process](https://github.com/AO-SF/ArduinoOS/wiki/Boot%20Process).
    * `/etc/shutdown` - ran by ``init`` when the system is shutting down. Currently implemented as a shell script which unmounts the user's home directory. Also see [Shutdown Process](https://github.com/AO-SF/ArduinoOS/wiki/Shutdown%20Process).
* `/home` - space for user's files. 1-4kb, stored in EEPROM (what remains after ``/etc`` has its cut) formatted as a 'MiniFs'. It is worth noting however that it is possible to edit ``/etc/startup`` from user space so that on next boot ``/home`` is targeting say an SD card
* `/lib` - contains assembler library source files for things such as the standard library, stored in read-only PROGMEM formatted as a 'MiniFs'. PC build only: there is no assembler inside the OS so they would only waste flash on the Arduino.
* `/media` - used to mount external drives such as SD cards (after they have been mapped to a virtual device in ``/dev``)
* `/tmp` - directory to create temporary files in. 2.5kb, stored in SRAM (exposed as ``/dev/ram``) formatted as a 'MiniFs'. Mainly used by the kernel process manager to store process state (one file ``/tmp/procN`` per process, see [Processes](https://github.com/AO-SF/ArduinoOS/wiki/Processes)) and for pipe buffers, but can be used from user space. It can be moved to larger storage at runtime with ``remount`` - see [SD Card Guide](https://github.com/AO-SF/ArduinoOS/wiki/SD-Card-Guide#using-a-file-on-the-card-as-extra-ram).
* `usr` - contains read only files such as utilities which are not important enough to be in ``/bin``
    * `/usr/bin` - contains non-essential binaries such as ``uptime`` and ``factor``, stored in read-only PROGMEM formatted as a 'MiniFs'. For a full list see [Programs/Utilities](https://github.com/AO-SF/ArduinoOS/wiki/User-Space-Programs).
    * `/usr/games` - games: a [Sokoban](https://en.wikipedia.org/wiki/Sokoban) style game and its levels and ``highlow`` (a number guessing game), plus any games added by local packages (see ``packages/README``). Stored in read-only PROGMEM formatted as a 'MiniFs'
    * `/usr/man` - man pages, stored in read-only PROGMEM formatted as a 'MiniFs'. Split into three categories:
        * `/usr/man/1` - user commands
        * `/usr/man/2` - system calls
        * `/usr/man/3` - standard library functions
        * `/usr/man/6` - games

# Storage Locations
The table below summaries the memory we have avaible when running on a Mega 2560.

| Location     | Size                             | Description |
|--------------|----------------------------------|-------------|
| PROGMEM      | 256kb (minus 8kb for bootloader) | Flash memory, which after the kernel has been flashed to the Arduino cannot be changed without flashing again, and so acts as a source of read-only data. This is used for things such as the utilities in ``/bin`` and man pages.
| SRAM         | 8kb                              | This is where kernel variables exist, including the stack. One of these kernel variables is a 2.5kb chunk (``/dev/ram``) reserved to be mounted as ``/tmp``, to guarantee we have a writable directory to store process state. |
| EEPROM       | 4kb                              | Memory which is preserved after a reset/power cycle.<br><br>The first 1kb is used for ``/etc`` so that the startup and shutdown scripts can be modified, providing a way to customise the boot and shutdown sequences without reinstalling the whole OS.<br><br>The remaining 3kb is currently used for the user's home directory, so that changes made persist between restarts. |
| SD Cards | Varies                               | Supported via SPI bus and kernel SD card reader module, mapped to e.g. ``/dev/sd``, and then mounted to e.g. ``/media/sd``. Cards formatted as FAT12/FAT16 can be read and written; see [SD Card Guide](https://github.com/AO-SF/ArduinoOS/wiki/SD-Card-Guide). |

# Virtual Device Files
Virtual device files are used to transparently manage the fact that the root directory is not actually a physical directory stored anywhere, but is a collection of storage media, hardware devices and software interfaces.

Such files come in three kinds:
* block device files - these represent chunks of memory with a particular format, together called a volume. Commonly refers to genuine storage such as EEPROM, represented by ``/dev/eeprom``, but can also point to heap memory in the kernel as is the case with ``/tmp``. These can either be flat files or directories containing children.
* character device files - these provide immediate byte level access to resources, in the form of reading and writing bytes at a time. The typical example is ``/dev/ttyS0`` which on the Arduino build is connected to the USB serial connection. Software examples include ``/dev/null`` and family.
* directory device files - these are used to create directories which do not exist on any medium, such as the root directory and ``/dev``. As these are not backed by any real storage they can only contain other virtual device files, not standard files.

The table below lists all current device files in ``/dev``.

| Path | Description |
|------|-------------|
| `/dev/eeprom` | Block device with the flat file format backed by the remaining 3kb of EEPROM left after ``/etc`` is allocated. |
| `/dev/full` | Reads return 0x00, writes fail. |
| `/dev/null` | Reads fail, writes succeed. |
| `/dev/ttyS0` | Connected to USB serial interface on the Arduino, or stdin/stdout if being emulated on a PC. |
| `/dev/urandom` | A pseudorandom number generator. |
| `/dev/zero` | Reads return 0x00, writes succeed |
| `/dev/pinX` | Character devices representing Arduino pins which can be read from or written to as one would expect. PC version contains emulation logic for this. |
| `/dev/spi` | Represents the SPI bus - can only be opened once providing a locking mechanism. |
| `/dev/sd` | If an SD card has been mounted it may be mapped to this file (and then mounted to e.g. ``/media/sd``). |
| `/dev/ram` | Block device backed by the kernel's 2.5kb RAM pool, formatted as MiniFs and mounted at ``/tmp`` on boot. |
| `/dev/pipeN` | Character devices created by the shell (via the ``pipeopen`` syscall) for each pipe, backed by a circular buffer in ``/tmp/pipeN``. Reading returns end of file once all writers have closed it, and writing fails once all readers have closed it. |

# Volume Formats
Block devices can be mounted with the ``mount`` utility (see ``man 1 mount``) in one of the following formats:

| Format | Description |
|--------|-------------|
| `customminifs` | MiniFs, the project's own simple format: a single directory of files (no sub-directories), allocated in 128 byte blocks, up to 32kb in total. Used for all built-in volumes (``/bin``, ``/etc``, ``/home``, ``/tmp`` etc). |
| `fat` | FAT12/FAT16 volumes (FAT32 and exFAT are not supported), read-write. Supports sub-directories. Names are case-insensitive; long names can be read, but new files must use 8.3 names (e.g. ``notes.txt``). Files and directories can be created (e.g. with ``mkdir``), written, resized and deleted. |
| `flatfile` | Exposes a device or file as a single file (essentially a runtime link). |
| `partitionN` | Maps partition N (1-4) of a device with an MBR partition table to the target, ready to be mounted itself. |
| `circbuf` | A circular buffer acting as a FIFO character device - this is how pipes are implemented. |

# Paths
All paths inside the kernel are absolute and normalised (e.g. ``/usr/./bin/../games`` becomes ``/usr/games``), and must fit in 64 bytes including the terminator. User programs may pass relative paths to any file syscall - they are resolved against the process's working directory (or, for ``openat``, against an open directory). A path which does not fit after resolving makes the syscall fail rather than being truncated.
