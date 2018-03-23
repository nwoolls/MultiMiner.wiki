# Network Devices

MultiMiner has excellent support for both [local devices](https://github.com/nwoolls/MultiMiner/wiki/Local-Devices) (such as USB ASICs and GPUs) as well as network devices.

* Start / Stop / Restart Mining
* Switch pools
* Reboot device(s)
* Execute commands remotely via SSH
* Scheduled restarting / rebooting
* Automatically restart "suspect" miners (e.g. AntMiners reporting Xs for chain status)
* Multi-select supported - actions can be taken on some / all of your networked ASICs

Network devices are standalone miners that have built in controllers: light-weight PCs with their own ethernet adapters.

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Network%20Devices.png)

Examples of such miners (in no particular order or preference) are:

* AntMiner S1 / S3
* RockMiner R3-Box
* ASICMINER Blade / Cube
* Raspberry Pi controllers (Hashra, Minera, MinePeon)

MultiMiner is the first and only miner to offer _no-touch_ monitoring and management of network devices. There are quite literally _no steps_ to take in MultiMiner in order to monitor other miners on your network. MultiMiner will automatically discover such devices and display them in their own group on the main screen.

## Network Device Configuration

Many network devices require some degree of configuration in order to permit monitoring and managing the miner. Some require you to SSH into the built in PC and edit a configuration file. Others allow you to manage the command line arguments through a web-based UI. And still some require no changes whatsoever to monitor them on the local network.

You should consult the documentation that came with your particular ASIC to determine how to allow RPC API access. We have provided some examples below for simplicity.

### RPC API Test
You can use the following shell script to test both RPC API access and the sanity of responses on either Linux or OS X:

https://github.com/nwoolls/MultiMiner/tree/master/RPC-API-Test

### AntMiner S1

1. SSH into the AntMiner (user/password: root/root)
2. Edit /etc/config/cgminer (e.g. using [vi](http://www.dummies.com/how-to/content/how-to-edit-files-with-vi.html))
3. Modify the api_allow argument to read option api_allow 'W:127.0.0.1,W:192.168.0.1/24' (for a 192.168.0.1-[based](http://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) network)
4. Restart the S1 (e.g. using sudo reboot)

### AntMiner S3

In addition to the steps listed above for the S1:

1. SSH into the AntMiner (user/password: root/root)
2. Edit /etc/init.d/cgminer
3. Locate the line beginning with ```PARAMS=``` and change it accordingly: ```PARAMS="$AOPTIONS $POOL1 $POOL2 $POOL3 $_pb $_ow $_bec --api-listen --api-allow $_aa --bitmain-checkn2diff --bitmain-hwerror --queue 4096"```
4. Restart the S3 (e.g. using sudo reboot)

The specific change is from ```--api-network``` to ```--api-allow $_aa``` (thanks to [kano](https://bitcointalk.org/index.php?topic=28402.msg8767981#msg8767981) for discovering).

### AntMiner S9

It is not currently possible to monitor AntMiner S9 devices with any software that relies on the _DEVS_ [RPC API](https://github.com/ckolivas/cgminer/blob/master/API-README) call. The fork of CGMiner found on AntMiner S9 ASICs does not respond properly to this call, as seen below.

```
pi@raspberrypi ~ $ echo -n "devs" | netcat W.X.Y.Z 4028
STATUS=E,When=1517454313,Code=10,Msg=No ,Description=bmminer 1.0.0|
```

The ```Code=10``` above means that the AntMiner S9 fork of CGMiner is returning _No Devices_ when queried:

https://github.com/ckolivas/cgminer/blob/master/api.c#L314

Until / unless this is fixed, AntMiner S9 ASICs will continue to have issues with any monitoring systems that use the _DEVS_ RPC API call, including MultiMiner.

### MinePeon

1. Access the MinePeon admin website
2. Click Settings
3. Under Miner Startup Settings, append the following: --api-listen --api-allow W:127.0.0.1,W:192.168.0.1/24 (for a 192.168.0.1-based network)
4. Click Save
5. Click Status, then Restart Miner

### RockMiner R3-Box

No additional steps are necessary for the R3-Box (and potentially other standalone RockMiner devices). Simply plug in your R3-Box and start mining and MultiMiner will discover your device within minutes.

### Spondoolies SP30 / 31 / 35

1. SSH into the SP30 (user/password: root/root)
2. Edit /etc/cgminer.conf (e.g. using [vi](http://www.dummies.com/how-to/content/how-to-edit-files-with-vi.html))
3. Modify the api_allow argument to read "api-allow":"W:127.0.0.1,W:192.168.0.1/24" (for a 192.168.0.1-[based](http://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) network)
4. Restart MinerGate / reboot the SP30 (e.g. using sudo reboot)

### KnC Titan

1. SSH into the Titan (user/password: pi/admin)
2. Edit /home/pi/knc-asic/RPi_system/[bfgminer.sh](https://raw.githubusercontent.com/KnCMiner/knc-asic/master/RPi_system/bfgminer.sh) (e.g. using [vi](http://www.dummies.com/how-to/content/how-to-edit-files-with-vi.html))
3. Modify the start-stop-daemon argument to read --api-allow="W:127.0.0.1/24,W:192.168.0.1/24" (for a 192.168.0.1-[based](http://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) network)
4. Restart the KnC Titan from the web UI or SSH (e.g. using sudo reboot)

### BTC Gardens

It is not currently possible to monitor BTC Garden devices with any software that relies on the _DEVS_ [RPC API](https://github.com/ckolivas/cgminer/blob/master/API-README) call. The fork of CGMiner found on BTC Gardens ASICs does not respond properly to this call, as seen below.

```
pi@raspberrypi ~ $ echo -n "devs" | netcat W.X.Y.Z 4028
STATUS=E,When=1410482156,Code=10,Msg=No ,Description=cgminer 4.3.3|
```

The ```Code=10``` above means that the BTC Garden fork of CGMiner is returning _No Devices_ when queried:

https://github.com/ckolivas/cgminer/blob/master/api.c#L314

Until / unless this is fixed, BTC Garden ASICs will continue to have issues with any monitoring systems that use the _DEVS_ RPC API call, including MultiMiner.

## Troubleshooting

First, refer to the above topics.

Specifically ensure your miners are configured properly and that the `RPC-API-Test` succeeds. There are also options under *Advanced Application Settings* for determining what subnets are scanned:

* https://github.com/nwoolls/MultiMiner/wiki/Settings#advanced-application-settings

You can also manually edit `NetworkDevicesConfiguration.xml` in the settings folder (`%appdata%\MultiMiner` on Windows, `~/.config/MultiMiner/` otherwise) to add / update entries with the format:

```
  <NetworkDevice>
    <IPAddress>W.X.Y.Z</IPAddress>
    <Port>4028</Port>
    <Sticky>true</Sticky>
    <Hidden>false</Hidden>
    <RecentCommands />
  </NetworkDevice>
```

If the devices still do not show, the likely cause is timeout due to latency.