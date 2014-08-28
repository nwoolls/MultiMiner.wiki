# Settings

You can access the settings in MultiMiner by clicking the Settings toolbar button.

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Settings.png)

The settings in MultiMiner are broken down into three groups:

* **Application**: settings related to application behavior
* **Miner**: settings related to crypto coin [mining](https://github.com/nwoolls/MultiMiner/wiki/Backend-Miners)
* **Online Services**: settings related to integration with [online services](https://github.com/nwoolls/MultiMiner/wiki/Online-Services)

## Application Settings

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Application%20Settings%20Group.png)

* **Launch when you log in to Windows**\*: MultiMiner will be launched after the user logs into Windows
* **Start the app minimized**: MultiMiner will be minimized to the task bar when it is launched
* **Minimize to the notification area**\*: MultiMiner will be hidden when minimized, displaying an icon in the Windows [notification area](http://en.wikipedia.org/wiki/Notification_area)
* **Begin mining when the app starts**: Mining will begin automatically after the app is launched
* **Delay mining by X seconds**: If the user opts to begin mining on startup, delaying mining may allow additional device initialization if the PC has recently be (re)booted

\* Windows only

### Advanced Application Settings

To customize advanced settings related to application behavior (as revealing where configuration files are stored):

1. Click the Settings toolbar button
2. Click Advanced application settings

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Configure%20Advanced%20Settings.png)

* **Log file path**: Specify an alternate path for storing [log files](https://github.com/nwoolls/MultiMiner/wiki/Log-Files)
* **Roll over logs**: Backup existing log files and start a new file once the size exceeds 1MB
* **X old set(s)**: Specify the number of backup log files to preserve if the user has opted to roll over logs
* **Shared config path**: Specify an alternate path for reading and writing non device-specific configuration files, allowing multiple machines to share MultiMiner configurations
* **Use a standard menu designed for accessibility**: Display a standard application menu created in collaboration with visually challenged miners for screen reading and accessibility
* **Automatically set GPU mining environment variables**: MultiMiner will automatically set environment variables (GPU_MAX_ALLOC_PERCENT and GPU_USE_SYNC_OBJECTS) before beginning mining, if they are not already set
* **Allow launching multiple instances of MultiMiner**: By default it is only possible to run one instance of MultiMiner at a time
* **Automatically detect Network Devices**: Uncheck to disable the automatic detection and monitoring of [Network Devices](https://github.com/nwoolls/MultiMiner/wiki/Network-Devices) on any of the PCs local networks

## Miner Settings

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Miner%20Settings%20Group.png)

* **Restart suspect miners**: MultiMiner will automatically restart [backend miners](https://github.com/nwoolls/MultiMiner/wiki/Backend-Miners) that have sick devices, dead devices, devices with zero hashrate, devices with sub-par hash-rates and devices that have stopped accepting shares (information about why the miner was restarted is logged in the [Process Log](https://github.com/nwoolls/MultiMiner/wiki/Process-Log))
* **Detect orphaned miners**: MultiMiner will detect backend miners on startup that it does not know about and prompt the user before closing them
* **Check for updates**: MultiMiner will automatically check for [updates](https://github.com/nwoolls/MultiMiner/wiki/Upgrading) to backend miners before [notifying](https://github.com/nwoolls/MultiMiner/wiki/Notifications) the user
* **Priority**: MultiMiner will use the specified priority when launching the backend miner process

### Advanced Miner Settings

To customize advanced settings related crypto coin mining:

1. Click the Settings toolbar button
2. Click Advanced miner settings

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Advanced%20Miner%20Settings.png)

### Advanced GPU Miner Settings

To customize advanced settings related specifically to GPU mining:

1. Click the Settings toolbar button
2. Click Advanced miner settings
3. Click Advanced GPU miner settings

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Configure%20GPU%20Miner%20Settings.png)

## Online Service Settings

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Service%20Settings%20Group.png)

### Advanced Service Settings

To customize advanced settings related online service integration:

1. Click the Settings toolbar button
2. Click Advanced service settings

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Configure%20Service%20Settings.png)