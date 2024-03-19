# Merged Data - Powered from External 12V Supply

In this configuration the data from the Flarm is merged with data from the SkyEcho.  The GDL-90 data is received by the SkyEcho2 conversion software on a Pi Zero2W which converts it into Flarm messages.  Rather than sending the messages directly they are sent via a named pipe (A software FIFO) to a second FlarmMerge program.  This receives RS-232 data from the Flarm via the MAX3232 module, merges it with the GDL-90 derived data and outputs the composite data stream to the Flarm display and the downstream S80.

[[/images/flarm_adapter-Flarm-S80-Ext.png|External power]]

Note that the Pi is powered whenever the Flarm is switched on.  This allows the use of a simple MAX3232 module to convert the voltage levels of the Flarm data between RS-232 (-5 to +5V) and the 3.3V TTL levels used by the Pi.  The implication of this is that the Pi and its software must be operating for Flarm data to be received by the Flarm display and S80.

The MAX3232 module is readily available - the one shown is produced by Sparkfun - see: [Sparkfun MAX3232 breakout board](https://www.sparkfun.com/products/11189)

Note that the SkyEcho2 software must be run with the --pipe option to output the data to the named pipe.  The default location is /opt/sky_echo/sky_echo_fifo but can be over-ridden on the command line.  Use the mkfifo command to created this e.g.:

```
sudo mkfifo /opt/sky_echo/sky_echo_fifo
sudo chmod ugo+rw /opt/sky_echo/sky_echo_fifo
```
