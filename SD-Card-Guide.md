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
