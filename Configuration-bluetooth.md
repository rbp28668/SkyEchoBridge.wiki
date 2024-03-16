# GDL90 to Bluetooth Flarm
This hardware configuration is shown below and is the simplest configuration. Here, the Pi receives the GDL-90 messages over Wifi, converts them to Flarm messages and sends them out over its serial port.  The HC06 serial bluetooth adapter handles the bluetooth  to an Android phone running XCSoar.  An Oudie will also work.

[[/images/flarm_adapter-Bluetooth.png|Bluetooth Feed]]

Note that you could use the Pi's internal bluetooth if you can pair it with your phone and have it stay paired.  The pairing operation does need console access though which is problematic when it's installed in an aircraft.  The HC06 modules are cheap and they're happy to pair with anything providing you enter the right PIN (usually set to 1234).  

As well as the hardware shown above, you also need a 1.5 amp, 5v supply for the Pi - Buck converter modules are readily available from the usual Chinese suppliers or from Ebay!  This allows the Pi to be powered from the glider's batteries.

The HC06 needs to be connected to the Pi's ground, 5v supply,  HC06's TXD to the PI's uart RXD pin and the HC06's RXD pin to the Pi's uart TXD pin.  Pi Pinouts are readily available so are not included here.   Note also, all the HC06 modules have the pins labelled on the bottom of the board.

Note also that the HC06 folder of this project contains code to set up the HC06, namely baud rate, device name and pin.  The code is pretty self explanatory with the settings at the top of the file.  This code is Python and will need Python3 to run it.