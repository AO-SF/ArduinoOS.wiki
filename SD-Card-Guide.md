[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a guide on using a MicroSD card reader and a MicroSD card to extend the storage capabilities of your board.

# Requirements
* Ensure you have obtained the source repository, compiled the kernel, and uploaded it to your Arduino, as explained [here](https://github.com/AO-SF/ArduinoOS/wiki/Arduino%20Quick%20Start%20Guide).
* An SPI based MicroSD card reader breakout board, such as [this one](https://www.adafruit.com/product/254) produced by Adafruit.
* A MicroSD card (note that we do not currently support all cards - newer ones are more likely to work)

# Wiring
First the card reader must be connected to the Mega's SPI bus, as the table below shows.

| Mega Pin | Card Reader Pin | Notes |
|----------|-----------------|-------|
|  -       | CD              | card detect pin (unused) |
|  D47     | CS              | slave select |
|  D51     | DI              | MOSI  |
|  D50     | DO              | MISO  |
|  D52     | CLK             | SCK   |
|  GND     | GND             | ground |
|  -       | 3v              | unused |
|  D46     | 5v              | power |

The MOSI, MISO and SCK pins are fixed, while ``D46`` and ``D47`` were chosen because below we will register the card reader as SPI device 0, and these are the pins associated with said device. See [Pins](https://github.com/AO-SF/ArduinoOS/wiki/Pins) for more information on the Mega's pins.

# Registering Card Reader as SPI Device
While SPI devices can be controlled fully from user space 'unregistered' (using any spare pins for power and slave select), for SD card readers we benefit from registering the device as such with the kernel. This allows the SD card SPI protocol code to run in kernel space, which is much faster.

To register the device we will use the ``spireg`` user space utility as follows: ``spireg 0 2``. This registers slot 0 as a type 2 device (an SD card reader). Use ``spiinfo`` to confirm this has worked. The device can later be deregistered by running ``spidereg 0``.

Once we have registered the SD card reader the kernel will keep the associated power pin low and slave select pin high until we want to use it.

# Mounting SD Card as Raw Block Device
Ensure the MicroSD card is inserted into the reader and then run ``spisdmnt 0 /dev/sd``. This attempts to mount the SD card to ``/dev/sd``, using the SPI card reader device we registered in slot 0. One can verify this has worked by checking if a new file ``/dev/sd`` has been created. Note that this can fail if the card is unsupported, try checking the kernel log output if this appears to be the case.

At this point the SD card is mounted in a 'raw' format where the card's data can be read/written directly, without involving any file system. You can verify the contents of the card by running ``hexdump /dev/sd`` (cancelling when done with ``ctrl+c``).

Note: as SD cards work in 512 byte blocks, the kernel caches the last block that was read/written and so to avoid data loss ensure the card is unmounted before ejecting. This would be achieved be calling the ``spidevicesdcardreaderunmount`` syscall ideally, but in user space no utility exists to do this. Instead doing ``spidereg 0`` will perform the unmounting step automatically.

# Mounting SD Card as Formatted Volume
Now that we have the virtual device file ``/dev/sd`` to represent the SD card, we can attempt to mount it properly as a file system. Currently the standard SD card format FAT is not supported, so instead we will have to make do with a MiniFs volume.

To create such a MiniFs volume the ``minifsbuilder`` tool can be used, see ``builder`` script for examples where we create ``/home`` and ``/eeprom``. Once an image has been produced it can be copied to your SD card using ``dd`` from a standard PC.

Once you have a correctly formatted SD card, we can run the following command to mount it: ``mount customminifs /dev/sd /media/sd``. The contents of the SD card should now populate the ``/media/sd`` directory. This directory can later be removed by doing ``unmount /dev/sd``.

# Notes
The two scripts ``/etc/startup.sh`` and ``/etc/shutdown.sh`` already contain code similar to that above to register a card reader and mount an SD card on startup, and to unmount and deregister them again on shutdown. One simply has to connect a card reader correctly as described above and reboot and it should be ready to use.

As mentioned above, due to an internal cache, if writing to an SD card ensure afterwards that ``shutdown`` is called which will unmount the card, forcing any cache data to be written to disk.
