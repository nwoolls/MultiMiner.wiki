# Local Devices

MultiMiner supports a wide variety of local devices (such as USB ASICs and GPUs) by using [BFGMiner](https://github.com/nwoolls/MultiMiner/wiki/Backend-Miners#bfgminer) as a [backend miner](https://github.com/nwoolls/MultiMiner/wiki/Backend-Miners) for detecting hardware.

You will need to ensure you have the right [system drivers](https://github.com/nwoolls/MultiMiner/wiki/Drivers) installed depending on the Operating System you are running.

## Scan Hardware

MultiMiner will automatically scan your system for local devices the first time it is run.

Afterward, you can scan for devices by using the [application context menu](https://github.com/nwoolls/MultiMiner/wiki/Getting-Started#application-menu).

![](https://github.com/nwoolls/MultiMiner/blob/master/Screenshots/App%20Context%20Menu.png)

### Settings

You can configure how hardware is scanned in the [Advanced Miner Settings](https://github.com/nwoolls/MultiMiner/wiki/Settings#advanced-miner-settings) dialog.

* **Arguments - Hardware scan**: Specify arguments that will be passed to BFGMiner when scanning for hardware
* **Disable USB probing**: Disable the (sometimes invasive) probing of USB devices during hardware scan

## Troubleshooting

First, ensure you have the right [system drivers](https://github.com/nwoolls/MultiMiner/wiki/Drivers) installed for your Operating System.

If you are still having trouble, MultiMiner logs both the arguments passed to BFGMiner as well as the output when scanning for mining hardware. These log files are stored in the OS-specific temporary directory.

### Windows

1. Launch Windows Explorer
2. Enter the following into the Address bar: ```%temp%```
3. Press _Return_
4. Navigate to the latest ListDevices .log files and double-click

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/List%20Devices%20Log%20-%20Windows.png)

### Mac OS X

1. Launch Terminal.app
2. Type each line (and press _Return_): 
```cd $TMPDIR
ls *ListDevices*log```
3. Type ```open``` and then enter the name of one of the files returned above, pressing _Return_

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/List%20Devices%20Log%20-%20OS%20X.png)