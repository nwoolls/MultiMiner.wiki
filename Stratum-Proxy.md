# Stratum Proxy

The [Stratum](https://mining.bitcoin.cz/stratum-mining) proxy feature in MultiMiner allows you to add a virtual proxy device. This device will show in its own group in the main screen and you can assign the device to mine crypto coins as you would a local or [network device](https://github.com/nwoolls/MultiMiner/wiki/Network-Devices).

You can then configure stand-alone devices and miners to use the MultiMiner IP address and Stratum proxy port as a mining pool host. MultiMiner will proxy the work from the stand-alone miner(s) to the pool configured for the device.

By enabling the [Perks](https://github.com/nwoolls/MultiMiner/wiki/Perks) in MultiMiner you gain access to adding unlimited proxy devices. This allows you to setup multiple virtual proxy devices for different crypto-coins and pools and to use the [Auto Mining Strategies](https://github.com/nwoolls/MultiMiner/wiki/Auto-Mining-Strategies) for multiple proxies.

To enable and configure Stratum proxy settings:

1. Click the [Settings](https://github.com/nwoolls/MultiMiner/wiki/Settings) toolbar button
2. Click [Advanced miner settings](https://github.com/nwoolls/MultiMiner/wiki/Settings#advanced-miner-settings)

<img src="https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Advanced%20Miner%20Settings.png" alt="Windows Setup Wizard" height="450" >

**Note** that once your proxy settings are configured you will need to click [Scan Hardware](https://github.com/nwoolls/MultiMiner/wiki/Local-Devices#scan-hardware) in the [application context menu](https://github.com/nwoolls/MultiMiner/wiki/Getting-Started#application-menu) to discover / display new virtual devices.

**In addition** you will need to click the Start button to start the backend miners that perform the proxying.