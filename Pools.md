# Pools

To begin using mining pools in MultiMiner simply click the Pools button in the toolbar.

<img src="https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Configure%20Coins.png" alt="Windows Setup Wizard" height="450" >

Mine pools are broken down by individual [crypto coins](https://github.com/nwoolls/MultiMiner/wiki/Crypto-Coins) in the list on the left.

Each crypto coin configuration can have multiple mining pools defined. These pools will be used in order based on a fail-over strategy: if the first pool is down the second will be used and so on. You can use the arrow buttons to adjust the order of pools.

## Advanced Settings

* **Pool arguments**: arguments passed to the [backend miner](https://github.com/nwoolls/MultiMiner/wiki/Backend-Miners) when this _pool_ is used
* **Coin arguments**: arguments passed to the backend miner when this _coin_ is used
* **Adjust profitability**: manually adjust the profitability information returned by [online services](https://github.com/nwoolls/MultiMiner/wiki/Online-Services)
* **Adjust by**: adjust the profitability (see above) by either addition or multiplication
* **Notify on block found**: display an unobtrusive [notification](https://github.com/nwoolls/MultiMiner/wiki/Notifications) when a block is found
* **Notify on share accepted**: display a notification when a share is accepted by the pool

