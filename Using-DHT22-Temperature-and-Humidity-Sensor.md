[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

This is a guide on using a DHT22 temperature and humidity sensor to use your board as a data logger.

# Requirements
* Ensure you have obtained the source repository, compiled the kernel, and uploaded it to your Arduino, as explained [here](https://github.com/AO-SF/ArduinoOS/wiki/Arduino%20Quick%20Start%20Guide).
* A DHT22 temperature and humidity sensor such as [this one](https://www.adafruit.com/product/385) produced by Adafruit.
* A pull-up resistor of around 4.7kOhms (optional - may work fine without)

# Wiring
First the sensor must be connected to the Mega via a pair of pins allocated to a `HW device` slot, as the table below shows. Note that pins for the DHT22 are described left-to-right.

| Mega Pin | DHT22 Pin | Notes |
|----------|-----------|-------|
| D44      | 1 - VCC   | +5v   |
| D45      | 2 - DATA  | single pin data channel  |
|          | 3 - unused |  |
| GND      | 4 - ground | ground |

``D44`` and ``D45`` were chosen because below we will later register the DHT22 sensor in HW device slot 1, and these are the pins associated with said slot. See [Pins](https://github.com/AO-SF/ArduinoOS/wiki/Pins) for more information on the Mega's pins.

<img src="https://github.com/AO-SF/ArduinoOS/raw/master/images/dht22_bb.png" height="300">

> Note: it can be useful to add a 4.7kOhms pull-up resistor between the Arduino's +5v and the data line, although it will probably work without over short distances.

# Reading Values
The DHT22 sensor we are using uses a single wire protocol to communicate with the Arduino. This protocol requires strict timings, and thus user space is not a suitable place to implement it. Instead we will use the kernel's concept of [HW Devices](https://github.com/AO-SF/ArduinoOS/wiki/Hardware-Devices) which allows us to register a DHT22 type device and let kernel space code handle all communication.

To register a HW device we use `hwreg` (in this case using slot 1, with the associated pins as described above). We can use `hwinfo` to confirm this was successful.

```
/bin$ hwinfo
0 SD card reader
1 unused
2 unused
3 unused
/bin$ hwreg 1 dht22
/bin$ hwinfo
0 SD card reader
1 DHT22 Sensor
2 unused
3 unused
```

Once the device is registered we can try to read the values. This can be done via syscalls, or more easily via `dht22read`, which prints the last read temperature and humidity values in a human-readable format.

```
/bin$ dht22read 1
23.5C 76.6%
```

A useful tip is to use the `watch` command to continuously print the sensor values to allow monitoring them over time. Stop the operation by pressing `ctrl+c`.

```
/bin$ watch 1 dht22read 1
23.5C 76.6%
23.5C 76.7%
23.5C 76.7%
23.5C 80.1%
23.5C 84.3%
23.6C 85.6%
23.7C 86.0%
27.6C 99.9%
26.9C 99.9%
26.7C 99.9%
27.5C 99.9%
```

# Automatic Registering
The two scripts ``/etc/startup.sh`` and ``/etc/shutdown.sh`` are ran at the expected times and thus can be used to automatically register a DHT22 sensor on boot and then tidy up again on shutdown. This is useful as any running programs can read temperature and humidity values at any time without worrying about registering and deregistering repeatedly.