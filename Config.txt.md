For a Pi Zero2 W, /boot/config.txt should have the following added to it:

```
[all]
enable_uart=1
gpu_mem=16
# Set presence bit on GPIO to Flarm interface
gpio=18=op,dh
# Stop bluetooth nicking the PL011 UART (i.e. the good one).
dtoverlay=disable-bt
```

Note that a Pi 5 doesn't need to disable bluetooth as it has multiple uarts, all PL011.  Also, config.txt lives in /boot/firmware rather than /boot.

Note 2 that by setting GPIO18 high, this sets passthrough on the hardware so flarm data will be passed straight through to the output without any intervention by the Pi.  This then needs to be set low once the bridge software is up and running.
