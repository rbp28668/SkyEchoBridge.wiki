Rather than cross compiling, the easiest way to build the software is to just download the code and compile it on the target Pi.
Note with raspbian you will need to install cmake first (sudo apt-get cmake)


```
#!/bin/bash
rm -f main.zip
wget https://github.com/rbp28668/SkyEchoBridge/archive/refs/heads/main.zip
unzip -uo main.zip

cd SkyEchoBridge-main
cmake .
make

cd FlarmMerge
cmake .
make
```