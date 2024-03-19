
# Configuring Wifi

## WPA Supplicant

This is the method still used on the 32-bit legacy OS derived from Debian Bullseye.  For later variants of Pi and Os this mechanism has changed as WPA supplicant is no longer used.  However, on the Raspberry Pi Zero 2 W, with the legacy operating system this is the way to do it!

Edit the wpa_supplicant.conf file as follows:

```
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```

Add the network definition for the SkyEcho device to the file as shown.  Note that the ssid for the SkyEcho will almost certainly be different.

Also reduce the priority of your home network to -999 as shown below.  This ensures that it will connect to the SkyEcho in preference but still allow connection to your home network for updates etc.


```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=gb

network={
        ssid="SkyEcho_4ABC"
        key_mgmt=NONE
}

network={
        ssid="My Home Network"
        psk=some_very_secret_key
        priority=-999
}

```

Note that if your home network has a hidden SSID you will need to add the option scan_ssid=1 to the network block (it should be there already).



