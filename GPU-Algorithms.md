# GPU Algorithms

MultiMiner ships with support for numerous GPU algorithms out-of-the-box, including:

* SHA-256
* Scrypt
* Ethash
* Equihash
* CryptoNight
* Scrypt-N
* Scrypt-Jane
* NeoScrypt
* Keccak
* Groestl
* Quark
* Lyra2RE
* X11, X13, X14, and X15

More importantly, the user can easily add support for any algorithm by providing a compatible [backend miner](https://github.com/nwoolls/MultiMiner/wiki/Backend-Miners).

To configure GPU algorithms:

1. Click the [Settings](https://github.com/nwoolls/MultiMiner/wiki/Settings) toolbar button
2. Click [Advanced miner settings](https://github.com/nwoolls/MultiMiner/wiki/Settings#advanced-miner-settings)
3. Click [Advanced GPU miner settings](https://github.com/nwoolls/MultiMiner/wiki/Settings#advanced-gpu-miner-settings)

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/Configure%20GPU%20Miner%20Settings.png)

**Note** that only forks of CGMiner, BFGMiner, and SGMiner are supported as the miner must support their standard [RPC API](https://github.com/ckolivas/cgminer/blob/master/API-README) for communications.