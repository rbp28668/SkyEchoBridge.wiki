Use the Raspberry Pi Imager to install Raspberry Pi Os on an SD card.  Assuming the Raspberry Pi Zero 2W you should:

Select *RASPBERRY PI ZERO 2 W* as the Raspberry Pi Device
 
Select *Raspberry Pi OS, (Other)*, then  *Raspberry Pi OS (Legacy 32-bit) Lite* (the Lite version has no graphical desktop)

Select the SD card under storage 

You want to set Configuration options before writing the SD card:
1. Enable ssh, 
2. set username/pwd (skyecho / skyecho).  
3. Set wireless details to connect to your local wifi.  
4. Set Hostname skyechobridge


Now boot the Pi, preferably with a HDMI monitor plugged in (you need a micro HDMI adapter cable).  Look for the IP address of the Pi in the messages - you'll likely see something like 192.168.0.41 - your address will be different.

It's easier to connect to the Pi using SSH, in the command line on a windows or linux box use:

```ssh skyecho@192.168.0.41```

(replacing the IP address with the one your Pi is listening on.)
The password will be the one you set up with the Raspberry Pi Imager.
Then run:

```
sudo apt-get update
sudo apt-get upgrade
sudo apt install cmake
```
