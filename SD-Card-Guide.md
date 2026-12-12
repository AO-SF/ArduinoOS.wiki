[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a guide on using a MicroSD card reader and a MicroSD card to extend the storage capabilities of your board.

# Requirements
* Ensure you have obtained the source repository, compiled the kernel, and uploaded it to your Arduino, as explained [here](https://github.com/AO-SF/ArduinoOS/wiki/Arduino%20Quick%20Start%20Guide).
* An SPI based MicroSD card reader breakout board, such as [this one](https://www.adafruit.com/product/254) produced by Adafruit. If you choose an alternative, make sure that it has hardware to reduce the Arduino pin's 5v output down to the 3v cards require.
* A MicroSD card (note that we do not currently support all cards - newer ones are more likely to work)

# Wiring
The card reader gets its own SPI bus on any four free pins, driven by the kernel in software, and is powered from the Mega's 5v (or 3v) and GND pins, as the table below shows.

| Mega Pin | Card Reader Pin | Notes |
|----------|-----------------|-------|
|  -       | CD              | card detect pin (unused) |
|  D26     | CS              | slave select |
|  D28     | DI              | MOSI  |
|  D29     | DO              | MISO  |
|  D30     | CLK             | SCK   |
|  GND     | GND             | ground |
|  5v      | 5v              | power (or connect the reader's 3v pin to the Mega's 3.3v instead) |

The four pins were chosen arbitrarily - any free digital pins will do.

Alternatively the reader can share the Mega's hardware SPI bus (DI to ``D51``, DO to ``D50``, CLK to ``D52``, with any pin for CS), which is faster. However many readers (and cards) keep driving DO even when they are not selected, which stops any other device on the bus working - for example the ATWINC1500 WiFi module then fails to register. Give such readers their own bus as above.

> Note: earlier versions powered the reader from a digital pin, so that it could be switched off. A pin can only supply around 40mA, while cards can draw several hundred milliamps, so this has been removed - power the reader from the 5v (or 3.3v) pin.

# Registering Card Reader as HW Device
While SPI devices can be controlled fully from user space 'unregistered', for SD card readers we benefit from registering the device with the kernel. This allows the SD card SPI protocol code to run in kernel space, which is much faster.

To register the device we will use the ``hwreg`` user space utility as follows: ``hwreg 0 sdcardreader D26 D28 D29 D30``. This registers the device using slot 0, with the CS, DI, DO and CLK pins in that order (pins can be given by their Arduino names, as here, or the kernel's own numbers). For a reader on the hardware SPI bus give only the CS pin, e.g. ``hwreg 0 sdcardreader D26``. Use ``hwinfo`` to confirm this has worked (it also lists the pins each device uses). The device can later be deregistered by running ``hwdereg 0``.

```
/bin$ hwinfo
0 unused
1 unused
2 unused
3 unused
/bin$ hwreg 0 sdcardreader D26 D28 D29 D30
/bin$ hwinfo
0 SD card reader (D26 D28 D29 D30)
1 unused
2 unused
3 unused
```

Once we have registered the SD card reader the kernel will keep its slave select pin high until we want to use it.

# Mounting SD Card as Raw Block Device
Ensure the MicroSD card is inserted into the reader and then run ``hwsdmnt 0 /dev/sd``. The card is initialised with a slow SPI clock, after which block reads and writes run as fast as the bus allows (4MHz on the hardware bus). This attempts to mount the SD card to ``/dev/sd``, using the SPI card reader device we registered in slot 0. One can verify this has worked by checking if a new file ``/dev/sd`` has been created. Note that this can fail if the card is unsupported, try checking the kernel log output if this appears to be the case.

At this point the SD card is mounted in a 'raw' format where the card's data can be read/written directly, without involving any file system. You can verify the contents of the card by running ``hexdump /dev/sd`` (cancelling when done with ``ctrl+c``).

```
/bin$ ls /dev
eeprom full null ttyS0 spi urandom zero pin0 pin1 pin2 pin3 pin4 pin5 pin6 pin7 pin8 pin12 pin13 pin14 pin15 pin16 pin17 pin18 pin19 pin20 pin21 pin22 pin23 pin24 pin25 pin31 pin35 pin36 pin37 pin48 pin49 pin50 pin59 pin60 pin61 pin62 pin88 pin89 pin90 pin91 pin92 pin93 pin94 pin95
/bin$ hwsdmnt 0 /dev/sd
  0:02:21:233 fr0755 WARNING SPI device SD card reader mount: block count too large, reducing from 31116288 to 8388607 (id=0, mountPoint='/dev/sd')
/bin$ ls /dev
eeprom full null ttyS0 spi urandom zero pin0 pin1 pin2 pin3 pin4 pin5 pin6 pin7 pin8 pin12 pin13 pin14 pin15 pin16 pin17 pin18 pin19 pin20 pin21 pin22 pin23 pin24 pin25 pin31 pin35 pin36 pin37 pin48 pin49 pin50 pin59 pin60 pin61 pin62 pin88 pin89 pin90 pin91 pin92 pin93 pin94 pin95 sd
/bin$ hexdump /dev/sd
EB 58 90 6D 6B 66 73 2E 66 61 74 00 02 10 20 00 02 00 00 00 00 F8 00 00 20 00 40 00 00 00 00 00 00 CC DA 01 4B 3B 00 00 00 00 00 00 02 00 00 
[ctrl+c pressed]
/bin$
```

The warning in the above example is because the kernel internally uses 32 bit file offsets, so the device file representing the card - ``/dev/sd`` - can only be 4gb maximum, and thus only the first 4gb of the card can be used.`

> Note: as SD cards work in 512 byte blocks, the kernel caches the last block that was read/written and so to avoid data loss ensure the card is unmounted before ejecting. Ideally this would be achieved be calling the ``hwdevicesdcardreaderunmount`` syscall, but currently there is no such user space utility to do this. Instead doing ``hwdereg 0`` will perform the unmounting step automatically.

# Mounting SD Card as Formatted Volume
Now that we have the virtual device file ``/dev/sd`` to represent the SD card, we can mount it properly as a file system.

## FAT
Cards formatted as FAT12 or FAT16 can be mounted directly (FAT32 and exFAT are not supported - most cards of 2gb or less come formatted as FAT16, otherwise format a partition of up to 2gb as FAT16 on a PC, e.g. ``mkfs.fat -F 16``). If the card has a partition table, first map the partition to its own device file:

```
mount partition1 /dev/sd /dev/sd1
mount fat /dev/sd1 /media/sd
```

or, if the card is formatted without a partition table, simply ``mount fat /dev/sd /media/sd``.

The volume is read-write: files can be created, written to, resized (e.g. with ``truncate``) and deleted. Names are case-insensitive, and while long file names can be read, new files must use 8.3 names (e.g. ``notes.txt``). Directories can be created with ``mkdir`` (again with 8.3 names), and removed with ``rm`` once empty. Command output can be saved straight to the card with the shell's redirection, e.g. ``ls /bin > /media/sd/list.txt`` (or ``>>`` to append).

## MiniFs
Alternatively a card can hold a MiniFs volume (the project's own format, limited to 32kb). To create one the ``aosf-minifsbuilder`` tool can be used, see ``builder`` script for examples where we create ``/home`` and ``/eeprom``. Once an image has been produced it can be copied to your SD card using ``dd`` from a standard PC. Then mount it with ``mount customminifs /dev/sd /media/sd``. The contents of the SD card should now populate the ``/media/sd`` directory. This directory can later be removed by doing ``unmount /media/sd``.

Note: it is possible to make a more standard disk image by using the `aosf-diskcreator` utility to pack the MiniFs volume as a partition with a master boot record style header. In this case the partition also needs mounting as an intermediate step, via `mount partition1 /dev/sd /dev/sd1` before doing `mount customminifs /dev/sd1 /media/sd` as before.

# Using a File on the Card as Extra RAM
By default ``/tmp`` - which holds the state and RAM of every process - is only 2.5kb, limiting how many processes can run and how much memory each can use. With a FAT card mounted, a file on the card can be used for ``/tmp`` instead, while the rest of the card remains usable as normal:

```
truncate 16384 /media/sd/ram
remount customminifs /media/sd/ram /tmp
```

``remount`` copies the existing contents of ``/tmp`` (including the running processes) across. Some limitations:
* it is much slower than the built-in RAM, as every memory access by a process goes through FAT to the card
* MiniFs volumes are limited to 32kb, and each process can still only use around 31kb of RAM
* the card must stay mounted until shutdown

# Automatic Mounting
The two scripts ``/etc/startup.sh`` and ``/etc/shutdown.sh`` are ran at the expected times and thus can be used to prepare a volume automatically on boot and then tidy up again on shutdown. In the standard kernel build they should already contain code similar to that given above to register a card reader and mount an SD card on startup, and to unmount and deregister them again on shutdown. One simply has to connect a card reader correctly as described above and reboot and the card should appear as ``/media/sd`` and be ready to use.

As previously mentioned, due to an internal cache, if writing to an SD card ensure afterwards that the ``shutdown`` utility is ran which will in the process unmount the card, forcing any cached data to be written to disk.

## Manual pages (extras)

To save flash, the Arduino build only includes a few manual pages (``man``, ``hwreg``, ``hwinfo``, ``hwsdmnt``, ``mount``, ``unmount`` and ``man 7 sdcard``). Building also creates an ``extras`` folder in the repository holding every manual page. Copy this folder onto the top level of the (FAT16) card with a PC - no formatting or disk image is needed and other files on the card are kept. With the card mounted at ``/media/sd``, ``man`` finds any page that is not built in under ``/media/sd/extras/man``.

## Example: logging temperature and humidity to a web page

The extras folder also holds an example web site, ``extras/www``, which charts temperature and humidity readings logged to ``/media/sd/log.csv`` (as ``time,temperature,humidity`` lines) by ``dhtlog``. It needs an ATWINC1500 WiFi module, and a DHT22 sensor (see [here](https://github.com/AO-SF/ArduinoOS/wiki/Using-DHT22-Temperature-and-Humidity-Sensor)) - or ``dhtlog fake`` generates plausible readings without one.

```
/bin$ dhtlog fake /media/sd/log.csv 60 &
/bin$ httpd 1 /media/sd/extras/www &
/bin$ listening on port 80
```

Then browse to the Arduino's IP address (shown by ``wifi``). The page fetches the data from two CGI scripts in ``extras/www/cgi-bin`` (see ``man 1 httpd``): ``last``, which runs ``tail`` to get the latest reading, and ``range``, which runs ``logrange`` to pick up to 200 readings evenly spread over the chosen hour, day, week or month (a binary search over the file, so this stays quick as the log grows). Expect a few seconds per request - every byte passes through the bytecode interpreter.

``extras/datalog.sh`` starts it all (registering the WiFi module in slot 1 on pins D22-D25, joining the network, then ``dhtlog`` and ``httpd``). To run it at boot, add two lines to ``/etc/startup`` - one mounting the card (``sdmount`` registers the reader and mounts the card's first partition at ``/media/sd``), one running the script with your WiFi network and password:

```
/bin$ echo sdmount 0 D26 D28 D29 D30 >> /etc/startup
/bin$ echo sh /media/sd/extras/datalog.sh NETWORK PASSWORD >> /etc/startup
/bin$ cat /etc/startup
```

A password containing spaces or any of ``# < > | &`` cannot be typed in a command line - edit ``/etc/startup`` on a PC instead, or change the password.
