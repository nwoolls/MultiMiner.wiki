# Drivers

Generally speaking, getting ASIC hardware properly recognized on Windows or Mac OS X will require the proper OS drivers. Depending on the device and the Operating System, you may or may not need to download and install additional drivers.

You should refer to the documentation that came with your ASIC to determine which driver to install. However, we have provided a list of devices and drivers below for simplicity.

## Silicon Labs USB to UART Driver

_Required_ for **Windows** & **Mac OS X**

[Download](http://www.silabs.com/products/mcu/pages/usbtouartbridgevcpdrivers.aspx) the driver from Silicon Labs

* R-Box
* ZeusMiner
* AntMiner USB
* Block Erupter

## FTDI Virtual COM Port Driver

_Required_ for **Windows** & **Mac OS X**

[Download](http://www.ftdichip.com/Drivers/VCP.htm) the driver from FTDI Ltd

* DualMiner
* BFL ASICs

## OS / Custom CDC Driver

_Required_ for **Windows**

For Linux, Mac OS X and Windows, the USB CDC (communications device class) driver built into the OS will be used for the ASIC.

However, on Windows an .INF file tailored for the device must be used in order to install the OS CDC driver. In addition, these .INF files are unsigned, which means you'll need to take additional steps on newer releases of Windows to install the .INF file.

[Example](https://www.google.com/search?q=windows+8+install+unsigned+driver) instructions for Windows 8

[Download](https://www.dropbox.com/s/w06b7nj1f07lv29/Windows_ASIC_CDC_Drivers.zip?dl=0) the .INF files from [Nate Woolls](https://github.com/nwoolls)

* Hex Fury
* GridSeed
* LittleFury
* TwinFury
* Bi Fury
* Red / Blue Fury

## Zadig USB Installer

_Required_ for **Windows**

For Linux, Mac OS X and Windows, the LibUSB / WinUSB driver will be used for the ASIC.

However, on Windows a utility must be used to associate the driver with the USB device.

[Download](http://zadig.akeo.ie) the utility from [Pete Batard](http://pete.akeo.ie/)

* HashBuster Micro

## OS USB / HID Driver

For these devices there is no additional driver to install. The OS USB HID (human interface device - e.g. mouse) driver will be used.

* NanoFury 1 / 2
* IceFury