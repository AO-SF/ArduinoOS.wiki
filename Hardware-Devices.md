[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
`Hardware Devices` - also known as `HW Devices` - are a way to expand the Arduino by using its pins to interface with connected hardware devices such as SD card readers. They provide safety by means of preventing writes to pins registered to devices, but also speed by allowing protocol code to run in kernel space rather than user space.

Devices first have to be registered to be used. This can be done from user space via the `hwdeviceregister` syscall or the `hwreg` utility. A slot must be chosen for the devices to use, with a maximum of 4 slots available, and a set of pins provided to interface with the hardware. Devices can also use other pins without registering them, such as those used for the SPI bus. 

# Device Types
## Unused (0)
This is the default state for each slot after booting.

## Keypad (1)
This is a device type designed to support 4x4 keypad with keys 0-9 and A-Z. Eight pins are required for channels A through H.

Once a keypad has been registered, it can be mounted to a file via the `hwdevicekeypadmount` syscall or the `hwkeypadmnt` utility. This will create a character device file which can be read to handle key presses.

## SD Card Reader (2)
This is a device type designed to support SPI based SD card readers. Either four pins are given - slave select (CS), DI, DO and CLK, in that order - giving the reader its own SPI bus driven by the kernel in software, or just the slave select pin, with the reader on the Mega's hardware SPI bus (see [Pins](https://github.com/AO-SF/ArduinoOS/wiki/Pins) for information on pins). Many readers keep driving DO even when not selected, which stops other devices on a shared bus (such as the WiFi module) working, so the reader's own bus is recommended. The reader is powered from the Mega's 5v (or 3.3v) pin and ground - see the [SD Card Guide](https://github.com/AO-SF/ArduinoOS/wiki/SD-Card-Guide).

Once a reader has been registered, SD cards can be mounted via the `hwdevicesdcardreadermount` syscall or the `hwsdmnt` utility. This allows the kernel to implement the SD card SPI protocol which allows for faster connection speeds and caching.

> Note: Devices registered as SD card readers require a 512 byte cache to be allocated for the entire time they registered. Using more than two such devices at once could cause RAM issues.

See [the SD card guide](https://github.com/AO-SF/ArduinoOS/wiki/SD-Card-Guide) for an example of using this type of device.

## DHT22 Sensor (3)
Mode used connect to a DHT22 temperature and humidity sensor and read said values. Two pins are required - power and data, with the device also connected to ground. Note that it is recommended to connect a pull-up resistor of approximately 4.7k Ohms to the data line.

Once registered the temperature and humidity values are read automatically by the kernel every 2s. The last read values can be accessed from user space via the `hwdevicedht22gettemperature` and `hwdevicedht22gethumidity` syscalls or the `dht22read` utility.

See [the DHT22 guide](https://github.com/AO-SF/ArduinoOS/wiki/Using-DHT22-Temperature-and-Humidity-Sensor) for an example of using this type of device.
## ATWINC1500 WiFi Module (4)
Supports Microchip/Atmel ATWINC1500 WiFi modules, such as the Adafruit ATWINC1500 breakout. Four pins are required, in this order: slave select (CS), reset (RST), enable (EN) and interrupt (IRQ). The module must also be connected to the Mega's SPI bus (MOSI D51, MISO D50, SCK D52), ground, and power (the Adafruit breakout's Vin takes 5V).

Registering resets the module, sets up its SPI protocol, starts its firmware and reads the firmware version and MAC address, which are written to the kernel log (run `kloglevel info` first to see them). If the module does not respond, registration fails and `hwreg` prints an error. For example, using D22-D25 (pin numbers 0-3; see [Pins](https://github.com/AO-SF/ArduinoOS/wiki/Pins)):

```
hwreg 1 winc1500 D22 D23 D24 D25
```

Once registered, join a network with the `wifi` utility (or the `hwdevicewinc1500connect` syscall), giving the password for WPA/WPA2 networks or leaving it out for open ones. It waits for an IP address and prints it:

```
wifi 1 MyNetwork MyPassword
connected, IP address 192.168.0.128
```

`wifi 1` prints the current state (including the signal strength once connected), and `wifi 1 -d` leaves the network. The password is not saved in the module, so the network must be joined again after a restart. Once connected, the system clock is set from the internet (in UTC).

TCP connections (2 at a time per module) can then be made with the `tcp` utility, which sends its input and prints the reply, e.g. to fetch a web page:

```
echo GET / HTTP/1.0 > /home/req
echo Host: example.com >> /home/req
echo >> /home/req
tcp 1 example.com 80 < /home/req
```

Or more simply, `httpget` builds the request itself and prints just the page body:

```
httpget 1 example.com
httpget 1 http://example.com:8080/page | head -n 5
```

While open, a connection is the character device file `/dev/tcpN`, which programs can read and write directly (see the `hwdevicewinc1500tcpopen` syscall).

UDP sockets work the same way as `/dev/udpN` (each write is sent as one datagram), and the `udp` utility sends each line of its input as a datagram and prints any replies. `ping` checks a host can be reached, using the module's built-in ping:

```
ping 1 example.com
```

The board can also be a server. `httpd` serves the files in a directory as a website, and `telnetd` gives a remote shell after asking for a password (connect with e.g. `nc IP 2323`):

```
httpd 1 /home
telnetd 1 MySecret
```

Note that telnetd does not encrypt anything, including the password, so only use it on a network you trust. Each module has 4 sockets, shared by connections, UDP sockets and servers.

> Note: TLS/HTTPS is not supported yet.
