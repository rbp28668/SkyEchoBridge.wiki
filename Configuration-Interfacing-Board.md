# Interfacing Board

This board is intended for when the Raspberry Pi doing the decoding / translation of the GDL-90 messages is powered from the S80.

The circuit is split into 2 separately powered sides - one powered from the Flarm itself (via the 3.3V supply it provides) and one from the Pi's 3.3V output.  Transistors are used to buffer - if the driving side has no power the transistor will be turned off.

Additionally, the circuit provides a single bit multiplexer to switch the RS-232 output between the input (passthrough) and the output of the Pi.  Unless there is power on the Pi side AND the pi output is driven low (it's inverted before driving the transistor base) the circuit will act as a passthrough so that Flarm operation is maintained.

[[/images/flarm_adapter-Interfacing.png|Interfacing board]]

The veroboard layou is shown below.  Track cuts are shown by a cross in a circle.  Grey horizontal lines show where the tracks are used.

[[/images/SkyEchoBridge.png|Interfacing board Layout]]