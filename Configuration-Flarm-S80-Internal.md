
In this configuration the data from the Flarm is merged with data from the SkyEcho.  The GDL-90 data is received by the SkyEcho2 conversion software on a Pi Zero2W which converts it into Flarm messages.  Rather than sending the messages directly they are sent via a named pipe (A software FIFO) to a second FlarmMerge program.  This receives RS-232 data from the Flarm via an interfacing board, merges it with the GDL-90 derived data and outputs the composite data stream to the Flarm display and the downstream S80.

[[/images/flarm_adapter-Flarm-S80-Int.png|Power from S80]]

Note that the Pi is powered by the +12V out from the S80. If it is not powered up and the interface board is being used then the interface board ensures that data will be passed between the Flarm and the Flarm Display/S80.

Note that the SkyEcho2 software must be run with the --pipe option to output the data to the named pipe.  The default location is /opt/sky_echo/sky_echo_fifo but can be over-ridden on the command line.  Use the mkfifo command to created this e.g.:

```
sudo mkfifo /opt/sky_echo/sky_echo_fifo
sudo chmod ugo+rw /opt/sky_echo/sky_echo_fifo
```
