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
* Grab pw from nvram show (It will be under option 2) or
* Run these commands that backup your factory settings partition, downloads a tool (bring your own httpd) that removes Vonage crap, and flashs that new image onto the partition, then clear nvram partition
     ``` sh
        cd /tmp
        dd if=/dev/mtd1 of=/tmp/fact-old.img
        wget http://pc.lan/ht802unlock
        chmod +x ht802unlock
        ./ht802unlock
        flash_erase /dev/mtd1
        cat /tmp/fact-new.img > /dev/mtd1
        flash_eraseall /dev/mtd2 ```
* Restart, login w/ default password


## Dump info
```
  V1.5A    Part Number -- 9614003715A
Software Version:	  Program-- 1.0.0.25    Bootloader -- 1.0.0.15    Core -- 1.0.0.19    Base -- 1.0.0.24
```
``` sh
while read line; do
    dev=$(echo "$line" | cut -d: -f1)
    name=$(echo "$line" | awk -F\" '{print $2}')

    if [ "$dev" != "dev" ]; then
        cat /dev/$dev > /tmp/${name}.img
    fi
done < /proc/mtd
```
* Find and kill httpd in ps aux
* httpd -h /tmp -p 80
* ls /tmp for names and download from http://ip/name.img
