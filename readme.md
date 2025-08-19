# HT8XX Unlock

## Prereqs
- Serial Cable
- Male Jumper Wires
- Hope

## Unlock Steps

* Wire GND,RX, and TX per image
![Pin-out Diagram](ht802_pinout.jpg)
* Connect to COM port, 115200 baud, 8 data bits, 1 stop bit, no parity or flow control
* Connect power, watch boot, once prompted, hit enter to drop into root shell
* Grab pw from nvram show (It will be under option 2) or start http server on your PC and download unlock file, chmod +x it, and run it (this will remove Vonage's firmware checks from your unit)
* Restart, login w/ default password


## Dump info
```
  V1.5A    Part Number -- 9614003715A
Software Version:	  Program-- 1.0.0.25    Bootloader -- 1.0.0.15    Core -- 1.0.0.19    Base -- 1.0.0.24
```