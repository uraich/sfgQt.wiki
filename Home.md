# **_sfgQt_**
## A protocol implementation and a Qt5 application for the ZFM-20 fingerprint reader
## Introduction
The ZFM-20 is an optical fingerprint reader which can be accessed through a serial protocol over a RS232 serial line. You can find a description of the module as well as some software in an [adafruit document](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-optical-fingerprint-sensor.pdf). Unfortunately the SFGDemo application program is closed source and for Windows only. I therefore decided to re-write the program (with some modifications to its functionality) using Qt5, which should allow to easily supply it on Linux and Windows. However, I have tested the program on Linux (Ubuntu) only.
The [ZFM-20 manual](https://cdn-shop.adafruit.com/datasheets/ZFM+user+manualV15.pdf) describes the serial protocol used to communicate with the module.
## Starting _sfgQt_ for the first time
After starting the program you must "Open Device" before interacting with the module. If you start _sfgQt_ for the first time and your ZFM-20 module runs on its default baud rate of 57600 bps then you should quickly see the blue message _Open device Success!_ in the status messages box. If however the baud rate of your fingerprint module has been modified, then you will see, after a short wait, the red message: _Could not establish serial connection.Please try the Find Baudrate button_ In this case you should select the _find Baudrate_ button, which will try to establish a connection on all of the standard baud rates:
* 9600 bps
* 19200 bps
* 38400 bps
* 57600 bps
* 115200 bps

The ZFM-20 module supports baudrates of i*9600 where i = 1 .. 12 but _sfgQt_ only allows the standard baud rates in the table above.
If the search is successful, you can open the device on the baud rate found. If not, you can try to disconnect and re-connect the USB to serial converter and try again.

This is how the main window looks like once the connection to the fingerprint reader is established.

![sfgQt main window](images/mainWindow.png)

How does the search work? The serial port is opened on 9600 baud. Then the _handshake_ command is issued. If the module answers with the _success_ confirmation code, then communication is established and the baud rate therefore correct. If not, the serial line is closed and re-opened on the next baud rate and the procedure is repeated.
The _Open Device_ button will open the serial port, check with the _handshake_ command that communication with the ZFM-20 is ok and read the system configuration using the _ReadSysPara_ command. The result is displayed in the _Hardware Information_ box. If the baud rate is wrong it will try the default baud rate of 57600 bps.

![sfgQt hardware information](images/hardwareInfo.png)

With the _Baudrate, Package-Size and Security-Level_ Combo boxes you can change these settings. The new settings will be stored in the ZFM-20 flash. If you change the baud rate then this setting will be first changed in the device and then the serial connection closed and re-opened with the new baud rate. Since the baud rate will be saved in the settings file (see below) when exiting the program, _sfgQt_ will try to open the serial connection with the new baud rate when starting the program again.
## Quitting the program
The program can be quitted either through the _exit_ button located under the status messages or the quit button in the _file_ menu. In this case information about the baud rate and about fingerprints that have been stored in the module's template database will be written to the settings file ($HOME/.config/UCC/sfgQt.conf). 
## Starting the program normally
When sfgQt will be opened next time the settings file will be read and the application state restored. If the information in the settings file is not consistent with the state of the template database a warning message will pop up. It may be a good idea to make a backup copy of the settings file once everything works as expected as the settings file might get corrupted if the program crashes.
## Capturing a fingerprint
The capture button allows to capture a fingerprint. The fingerprint image can be uploaded to the host computer and displayed (the _Upload Image_ button will become active as soon as a fingerprint has been captured). Once it is uploaded it will be shown instead of the SFG logo. 

![sfgQt Capture](images/capture.png)

When capturing the fingerprint you must put a finger onto the reader. The progress bar will be activated and it will be stopped only when the finger has been seen on the reader and the image taken or when _Cancel Operation_ button. When the progress bar come to the end, capturing will be stopped with a timeout error. The _Continuous Capture_ button works the same way only that the procedure restarts automatically when no finger has been seen.

You can create a bitmap file from the fingerprint image and save it using the _Save Image_ button. When saving to the bitmap file a file selection dialog will come up. 

![Image Folder Textbox](images/fileSelect.png)

The default folder to which the bitmap file will be saved will be pre-defined with the default image directory. If you change this directory in the file selection dialog the new selection will be used for future saves. The same image directory is used when saving the image source, binary image file or thin image file (see below). It is displayed in the _Image Folder_ text box.

![Image Folder Textbox](images/imageDir.png)

This file can be viewed an image viewer like _eog_. 

![Image Folder Textbox](images/image.bmp.png)
