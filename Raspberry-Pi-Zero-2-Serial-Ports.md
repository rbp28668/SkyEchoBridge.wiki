On an unmolested Pi Zero 2W   /dev/serial1 is a symlink to ttyAMA0.

The documentation says that for Raspberry Pi Zero W / Raspberry Pi Zero 2 W:
* Primary Console - UART1
* Secondary Bluetooth - UART0

However, after enabling serial using raspi-config we see:
```
ls -l /dev/serial*
lrwxrwxrwx 1 root root 5 Mar  4 20:30 /dev/serial0 -> ttyS0
lrwxrwxrwx 1 root root 7 Mar  4 20:30 /dev/serial1 -> ttyAMA0
```

Unfortunately ttyS0 is a "mini-uart" that has several limitations and for this purpose we really want to use ttyAMA0 which is a full-blown uart with a decent sized fifo etc.  The other snag here is that /ttyAMA0 is used by bluetooth.

The fix for this is to add:
```
dtoverlay=disable-bt
```
to /boot/config.txt. disable-bt disables the Bluetooth device and makes the first PL011 (UART0) the primary UART. You must also disable the system service that initialises the modem, so it does not connect to the UART, ```using sudo systemctl disable hciuart```.

After disabling bluetooth we have:
```
ls -l /dev/serial*
lrwxrwxrwx 1 root root 7 Mar  4 20:49 /dev/serial0 -> ttyAMA0
lrwxrwxrwx 1 root root 5 Mar  4 20:49 /dev/serial1 -> ttyS0
```

There are some useful links that talk about this:

[https://www.raspberrypi.com/documentation/computers/config_txt.html](https://www.raspberrypi.com/documentation/computers/config_txt.html)

[https://www.raspberrypi.com/documentation/computers/configuration.html#primary-uart](https://www.raspberrypi.com/documentation/computers/configuration.html#primary-uart)
