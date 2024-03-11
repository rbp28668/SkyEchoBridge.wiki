In hardware GPIO 18 is set to control a one bit multiplexer that either selects the output data stream from the serial input or from the serial output of the Pi.

The config.txt file contains a line that sets GPIO 18 to output high.  This gets the hardware to bypass the pi and operate as if the pi wasn’t there.  The pi can still read the data from the flarm but not intercept it.

On a Pi Zero2 W it can be then set low once the software has started by:

```raspi-gpio set 18 op dl```

which sets 18 as output (it should be already) and drive low. 
Note - GPIO output is inverted by 74HC00 gate so is active low.  

**Output high** - passthrough - the hardware acts as a passthrough irrespective of what the Pi is doing.  Set this with:
```raspi-gpio set 18 op dh```

**Output low** - data from Pi sent to S80 - the pi has to be copying data from input to output. Set this with:
```raspi-gpio set 18 op dl```
