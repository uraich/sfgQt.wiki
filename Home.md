# **_sfgQt_**
## A protocol implementation and a Qt5 application for the ZFM-20 fingerprint reader
## Introduction
The ZFM-20 is an optical fingerprint reader which can be accessed through a serial protocol over a RS232 serial line. You can find a description of the module as well as some software in an [adafruit document](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-optical-fingerprint-sensor.pdf). Unfortunately the SFGDemo application program is closed source and for Windows only. I therefore decided to re-write the program (with some modifications to its functionality) using Qt5, which should allow to easily supply it on Linux and Windows. However, I have tested the program on Linux (Ubuntu) only.
## Starting _sfgQt_ for the first time
After starting the program you must "Open Device" before interacting with the module. If you start _sfgQt_ for the first time and your ZFM-20 module runs on its default baud rate of 57600 bps then you should quickly see the blue message _Open device Success!_ in the status messages box. If however the baud rate of your fingerprint module has been modified, then you will see, after a short wait, the red message: _Could not establish serial connection. Is the fingerprint module connected? or wrong baud rate?_ In this case you should select the "find Baudrate" button, which will try to establish a connection on all of the standard baud rates:
* 9600 bps
* 19200 bps
* 38400 bps
* 57600 bps
* 115200 bps
If the search is successful, you can open the device on the baud rate found.
This is how the main window looks like once the connection to the fingerprint reader is established
![sfgQt main window](images/mainWindow.png)
