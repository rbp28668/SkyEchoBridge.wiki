# Raspberry Pi 5 Serial Ports

**Note - it's not intended that the SkyEcho2 / FlarmMerge software is run on a Pi5 in the cockpit as the 5 is bulkier and uses more power than the Pi Zero 2W.**  

However, (especially with an attached SSD) the Pi5 makes a a good development and test platform and, with the number of serial ports available makes a good test platform as it can emulate a Flarm device providing serial data,  run the SkyEcho2 / FlarmMerge software,  provide GDL-90 data and finally accept and display serial data as the S80 / Oudie would.

The Raspberry Pi 5 has a number of PL011 UARTS courtesy of the RP1 chip.  These are disabled by default and enabling the uart in raspi-config just gives the normal GPIO pin14/15 uart 0 and /dev/serial0 -> ttyAMA10 as usual.  The documentation on how to enable the others is somewhat light (i.e. read absent) as of March 24.

However, running  pinctrl funcs | grep TXD provides:

```
0, ID_SD/GPIO0, SPI0_SIO3, DPI_PCLK, TXD1, SDA0, -, SYS_RIO00, PROC_RIO00, PIO0, SPI2_CE0
4, PIN7/GPIO4, GPCLK0, DPI_D0, TXD2, SDA2, RI0, SYS_RIO04, PROC_RIO04, PIO4, SPI3_CE0
8, PIN24/GPIO8, SPI0_CE0, DPI_D4, TXD3, SDA0, -, SYS_RIO08, PROC_RIO08, PIO8, SPI4_CE0
12, PIN32/GPIO12, PWM0_CHAN0, DPI_D8, TXD4, SDA2, AAUD_LEFT, SYS_RIO012, PROC_RIO012, PIO12, SPI5_CE0
14, PIN8/GPIO14, PWM0_CHAN2, DPI_D10, CTS4, SDA3, TXD0, SYS_RIO014, PROC_RIO014, PIO14, SPI5_SIO0
30, HOST_SDA/GPIO30, SD1_DAT0, SDA5, I2S2_SDI0, SPI6_SCLK, TXD5, SYS_RIO12, PROC_RIO12, -, -
```

and similarly for RXD:

```
1, ID_SC/GPIO1, SPI0_SIO2, DPI_DE, RXD1, SCL0, -, SYS_RIO01, PROC_RIO01, PIO1, SPI2_SIO1
5, PIN29/GPIO5, GPCLK1, DPI_D1, RXD2, SCL2, DTR0, SYS_RIO05, PROC_RIO05, PIO5, SPI3_SIO1
9, PIN21/GPIO9, SPI0_MISO, DPI_D5, RXD3, SCL0, -, SYS_RIO09, PROC_RIO09, PIO9, SPI4_SIO0
13, PIN33/GPIO13, PWM0_CHAN1, DPI_D9, RXD4, SCL2, AAUD_RIGHT, SYS_RIO013, PROC_RIO013, PIO13, SPI5_SIO1
15, PIN10/GPIO15, PWM0_CHAN3, DPI_D11, RTS4, SCL3, RXD0, SYS_RIO015, PROC_RIO015, PIO15, SPI5_SCLK
31, HOST_SCL/GPIO31, SD1_DAT1, SCL5, I2S2_SDO0, SPI6_CE0, RXD5, SYS_RIO13, PROC_RIO13, -, -
```

which looks promising and  cat /boot/firmware/overlays/README gives (a lot more than) :

```
Name:   uart0-pi5
Info:   Enable uart 0 on GPIOs 14-15. Pi 5 only.
Load:   dtoverlay=uart0-pi5,<param>
Params: ctsrts                  Enable CTS/RTS on GPIOs 16-17 (default off)

Name:   uart1-pi5
Info:   Enable uart 1 on GPIOs 0-1. Pi 5 only.
Load:   dtoverlay=uart1-pi5,<param>
Params: ctsrts                  Enable CTS/RTS on GPIOs 2-3 (default off)

Name:   uart2-pi5
Info:   Enable uart 2 on GPIOs 4-5. Pi 5 only.
Load:   dtoverlay=uart2-pi5,<param>
Params: ctsrts                  Enable CTS/RTS on GPIOs 6-7 (default off)

Name:   uart3-pi5
Info:   Enable uart 3 on GPIOs 8-9. Pi 5 only.
Load:   dtoverlay=uart3-pi5,<param>
Params: ctsrts                  Enable CTS/RTS on GPIOs 10-11 (default off)

Name:   uart4-pi5
Info:   Enable uart 4 on GPIOs 12-13. Pi 5 only.
Load:   dtoverlay=uart4-pi5,<param>
Params: ctsrts                  Enable CTS/RTS on GPIOs 14-15 (default off)
```

The clue is in the -pi5 suffix so adding: 

```
dtparam=uart0=on
dtoverlay=uart0-pi5
dtoverlay=uart1-pi5
dtoverlay=uart2-pi5
dtoverlay=uart3-pi5
dtoverlay=uart4-pi5
```

to /boot/firmware/config.txt results in the appearance of  ttyAMA0     ttyAMA1     ttyAMA10  ttyAMA2   ttyAMA3    ttyAMA4   in /dev.  Conveniently, the info part above, along with the output of pinctrl funcs tells us which pins each UART connects to.