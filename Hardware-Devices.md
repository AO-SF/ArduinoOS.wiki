[Home](https://github.com/AO-SF/ArduinoOS/wiki/Home)

# Overview
`Hardware Devices` - also known as `HW Devices` - are a way to use Arduino pins to interface with connected hardware devices such as SD cards. They provide safety by means of preventing writes to pins registered to devices, but also speed by allowing protocol code to run in kernel space rather than user space.

Devices first have to be registered to be used. This can be done from user space via the `hwdeviceregister` syscall or the `hwreg` utility. A slot must be chosen for the devices to use, with a maximum of 4 slots available. The slot chosen determines which pair of pins are used to interface with the device. These two pins are known as the `power pin` and the `data pin` - where the former can be used to power up/down the device and the latter is fairly generic with its use depending on the device type.

# Device Types
## Unused
TODO

## Raw
TODO

## SD Card Reader
TODO

## DHT22 Sensor
TODO