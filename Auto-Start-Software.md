

Anything in the file /etc/rc.local will be run on startup so edit this to run the SkyEcho2 and FlarmMerge software (as necessary):

```sudo nano /etc/rc.local```

Add:
```
/opt/sky_echo/FlarmMerge &
sleep 1
/opt/sky_echo/SkyEcho2 --pipe --no_tx &
sleep 1
raspi-gpio set 18 op dl
```

**before** the final *exit 0* line.

this starts up both parts of software and sets the output port to tell the interface board to take the serial output from the Pi.  The sleep statements give the software time to start up.  Note the & signs that start the programs as background processes.
