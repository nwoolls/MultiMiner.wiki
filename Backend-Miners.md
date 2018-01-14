# Backend Miners

MultiMiner uses a set of command-line miners on the backend in order to provide both hardware scanning and the the mining implementation.

These backend miners are _automatically_ downloaded and kept up-to-date by MultiMiner.

## BFGMiner

[BFGMiner](https://github.com/luke-jr/bfgminer) is the primary backend miner for MultiMiner. When you run MultiMiner for the first time, BFGMiner will automatically be installed.

BFGMiner provides the hardware scanning feature found in MultiMiner, discovering available devices for mining including ASICs, FPGAs, GPUs, and CPUs.

BFGMiner is also the sole SHA-256 backend miner and provides the mining implementation for all SHA-2 ASICs, GPU and CPU mining.

Finally, BFGMiner is also the default Scrypt backend miner.

## GPU Miners

A variety of backend GPU miners are supported out-of-the-box by MultiMiner, including:

* [SGMiner](https://github.com/sgminer-dev/sgminer) (including AZN [fork](https://github.com/aznboy84/sgminer))
* [SPH-SGMiner](https://github.com/prettyhatemachine/sph-sgminer) (including LB [fork](https://github.com/lasybear/sph-sgminer_x11mod))
* [SGMiner-GM](https://github.com/genesismining/sgminer-gm)
* [MaxcoinCGMiner](https://github.com/Max-Coin/cgminer)

Additionally, the user can add any additional miner backend by simply copying it to a new folder under the `MultiMiner\Miners` directory. Afterward the miner will be available in the [GPU Miner Settings](https://github.com/nwoolls/MultiMiner/wiki/Settings#advanced-gpu-miner-settings) dialog.

**Note** that only forks of CGMiner, BFGMiner, and SGMiner are supported as the miner must support their standard [RPC API](https://github.com/ckolivas/cgminer/blob/master/API-README) for communications.