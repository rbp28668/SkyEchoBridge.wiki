Rather than cross compiling, the easiest way to build the software is to just download the code and compile it on the target Pi.
Note with raspbian you will need to install cmake first (sudo apt-get cmake)

First, create the folder where the output files will go:

```
sudo mkdir /opt/sky_echo
sudo chmod ugo+rw /opt/sky_echo
```

The following script will download the software, build it and install it.  Copy the contents into a file update.sh.   Make it executable (chmod ugo+x update.sh) then run it with ./update.sh

```
#!/bin/bash
rm -f main.zip
wget https://github.com/rbp28668/SkyEchoBridge/archive/refs/heads/main.zip
unzip -uo main.zip

cd SkyEchoBridge-main
cmake .
make
cp SkyEcho2 /opt/sky_echo

cd FlarmMerge
cmake .
make
cp FlarmMerge /opt/sky_echo
```
