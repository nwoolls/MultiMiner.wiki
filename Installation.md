# Downloads

Releases of MultiMiner can be downloaded from the GitHub Releases page:

http://releases.multiminerapp.com

### Note on Malware

Depending on your OS and configuration, it is possible (and even likely) that the downloads here may be flagged as *malware* or a *virus*. This is the case with most / all crypto mining software as it is often used in malicious ways.

* https://www.google.com/search?q=crypto+mining+software+flagged+as+malware

While I cannot officially advise you to disable anti-malware or anti-virus defenses, it is likely you will need to do so to successfully download and install mining software.

If you have any doubts or questions, you can always download the source code and build it yourself.

# Windows

1. Download and run the installer (.exe) file at the above link and follow the on-screen instructions
        
<img src="https://github.com/nwoolls/MultiMiner/raw/master/Screenshots/Windows%20Setup%20Wizard.png" alt="Windows Setup Wizard" height="350" >

The installer runs without needing admin rights and does not install to Program Files so as not to be intrusive. However, if you prefer you can use the zip file:

1. Download and extract the `MultiMiner-X.Y.Z.zip` file at the [GitHub Releases page][12]
   * *Not* the `MultiMiner-X.Y.Z.exe` installer, *not* the `MultiMiner-X.Y.Z.app.zip` file, *not* the "Source code" .zip file
2. Launch `MultiMiner.Win.exe` to get started

# Linux Installation (Debian-Based)

1. Install the latest version of [Mono][8]

        sudo apt-get install mono-complete
        
2. Install BFGMiner using apt-get

        sudo apt-get update
        sudo apt-get install bfgminer
        
3. Download and extract the `MultiMiner-X.Y.Z.zip` file at the [GitHub Releases page][12]
   * *Not* the `MultiMiner-X.Y.Z.exe` installer, *not* the `MultiMiner-X.Y.Z.app.zip` file, *not* the "Source code" .zip file
4. Run MultiMiner.Win.exe using mono:

        mono --arch=32 MultiMiner.Win.exe
        
<img src="https://github.com/nwoolls/MultiMiner/raw/master/Screenshots/Main%20Screen%20-%20Linux.png" alt="Main Screen - Linux" height="350" >

# Mac OS X

1. Install Xquartz available [here][7]
2. Install the latest version of [Mono][8] for Mac OS X
3. Download and extract the __.app__.zip file at the [GitHub Releases page][12]
4. Launch MultiMiner.app to get started

MultiMiner will automatically download redistributable binaries of BFGMiner from the [Xgminer-OSX][13] project.

<img src="https://github.com/nwoolls/MultiMiner/raw/master/Screenshots/Main%20Screen%20-%20OS%20X.png" alt="Main Screen - OS X" height="350" >

## Troubleshooting

Note that it takes time for the X Window system to start on OS X. The first run of MultiMiner also downloads BFGMiner and scans for hardware.

If you are having trouble launching or using MultiMiner on OS X, you can get detailed information by either launching Console.app or:

1. Launch Terminal.app
2. Type: ```cd ~/Desktop/MultiMiner.app/Contents/Resources``` (assuming MultiMiner.app is on your desktop)
3. Type: ```mono --arch=32 MultiMiner.Win.exe``` and press Return

# ARM Installation (BeagleBone, Raspberry Pi)

1. Download and extract the zip file at the [GitHub Releases page][12]
2. Install BFGMiner. For OS X, you can find packages and for doing so [here][5] and instructions for using them [here][6].
3. Install the latest version of [Mono][8] for your OS. For the BeagleBone Black, see [this](http://pingfu.net/programming/troubleshooting/hardware/2014/10/23/mono-debian-package-armhf-beaglebone-black.html) link.
4. Run MultiMiner.TUI.exe using mono:

        mono --arch=32 MultiMiner.TUI.exe

![TUI](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/TUI%20Main%20Screen.png)

# Generic Mono Installation

1. Download and extract the zip file at the [GitHub Releases page][12]
2. Install BFGMiner. For OS X, you can find packages and for doing so [here][5] and instructions for using them [here][6].
3. Install X11. Under OS X you should install Xquartz available [here][7].
4. Install the latest version of [Mono][8] for your OS.
5. Run MultiMiner.Win.exe using mono:

        mono --arch=32 MultiMiner.Win.exe
        

[1]: https://github.com/ckolivas/cgminer
[2]: https://github.com/luke-jr/bfgminer
[3]: https://www.dropbox.com/s/ne5eywfx8v7hneb/MultiMiner-1.0.7.zip
[4]: http://ck.kolivas.org/apps/cgminer/
[5]: http://homebrew.xgminer.com
[6]: http://howto.xgminer.com
[7]: http://xquartz.macosforge.org/
[8]: http://www.mono-project.com/Main_Page
[9]: http://coinchoose.com/
[10]: http://luke.dashjr.org/programs/bitcoin/files/bfgminer/
[11]: https://www.dropbox.com/s/o08inghtw7ut1an/MultiMiner-1.0.7.exe
[12]: https://github.com/nwoolls/MultiMiner/releases
[13]: http://xgminer.com
[14]: http://www.mobileminerapp.com
[15]: http://talk.multiminerapp.com
[16]: https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.Xgminer
[17]: https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.Xgminer.Api
[18]: https://github.com/luke-jr/bfgminer/blob/bfgminer/README.RPC
[19]: https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.Example
[20]: http://www.silabs.com/products/mcu/pages/usbtouartbridgevcpdrivers.aspx
[21]: http://minecoin.net/bluefuryredfury-driver-for-windows/
[22]: http://www.ftdichip.com/Drivers/VCP.htm
[23]: http://zadig.akeo.ie/
[24]: http://support.amd.com/en-us/download
[25]: http://store.bitcoin.org.pl/support