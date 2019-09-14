[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
`Hardware Devices` - also known as `HW Devices` - are a way to expand the Arduino by using its pins to interface with connected hardware devices such as SD card readers. They provide safety by means of preventing writes to pins registered to devices, but also speed by allowing protocol code to run in kernel space rather than user space.

Devices first have to be registered to be used. This can be done from user space via the `hwdeviceregister` syscall or the `hwreg` utility. A slot must be chosen for the devices to use, with a maximum of 4 slots available. The slot chosen determines which pair of pins are used to interface with the device. These two pins are known as the `power pin` and the `data pin` - where the former can be used to power up/down the device and the latter is fairly generic with its use depending on the device type. See the [Pins](https://github.com/AO-SF/ArduinoOS/wiki/Pins) page for information on which pins are used for which device slots.

# Device Types
## Unused (0)
This is the default state for each slot after booting. While in this state the power pin is low and the data pin is high, and both pins cannot be written to from user space.

Note: the choice of power pin loow and data pin high is to try to keep devices powered down where possible, and also keep SPI devices deselected if applicable.

## Raw (1)
A special mode which allows user space to access the two associated pins in a safe way by preventing other devices from being registered to the same pins. 

## SD Card Reader (2)
This is a device type designed to support SPI based SD card readers. The reader should be connected to the power pin and the data pin, with the data pin connecting to the reader's `slave select` pin, and also to the Mega's SPI bus (see [Pins](https://github.com/AO-SF/ArduinoOS/wiki/Pins) for information on pins).

Once a reader has been registered, SD cards can be mounted via the `hwdevicesdcardreadermount` syscall or the `hwsdmnt` utility. This allows the kernel to implement the SD card SPI protocol which allows for faster connection speeds and caching.

> Note: Devices registered as SD card readers require a 512 byte cache to be allocated for the entire time they registered. Using more than two such devices at once could cause RAM issues.

See [the SD card guide](https://github.com/AO-SF/ArduinoOS/wiki/SD-Card-Guide) for an example of using this type of device.

## DHT22 Sensor (3)
Mode used connect to a DHT22 temperature and humidity sensor and read said values. The DHT22 can be powered from a constant +5v pin, but is better connected to the associated device power pin, with the data pin being used for the single wire communication channel. Note that it is recommended to connect a pull-up resistor of approximately 4.7k Ohms to the data line.

Once registered the temperature and humidity values are read automatically by the kernel every 2s. The last read values can be accessed from user space via the `hwdevicedht22gettemperature` and `hwdevicedht22gethumidity` syscalls or the `dht22read` utility.

See [the DHT22 guide](https://github.com/AO-SF/ArduinoOS/wiki/Using-DHT22-Temperature-and-Humidity-Sensor) for an example of using this type of device.