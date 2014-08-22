# Backend Miners

MultiMiner uses a set of command-line miners on the backend in order to provide both hardware scanning and the the mining implementation.

## BFGMiner

BFGMiner is the primary backend miner for MultiMiner. When you run MultiMiner for the first time, BFGMiner will automatically be installed.

BFGMiner provides the hardware scanning feature found in MultiMiner, discovering available devices for mining including ASICs, FPGAs, GPUs, and CPUs.

BFGMiner is also the sole SHA-256 backend miner and provides the mining implementation for all SHA-2 ASICs, GPU and CPU mining.

Finally, BFGMiner is also the default Scrypt backend miner.

## GPU Miners

A variety of backend GPU miners are supported out-of-the-box by MultiMiner, including:

* SGMiner (including AZN fork)
* SPH-SGMiner (including LB fork)
* MaxcoinCGMiner

Additionally, the user can add any additional miner backend by simply copying it to a new folder under the MultiMiner\Miners directory.