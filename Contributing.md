# Contribute to Development

MultiMiner is an Open Source project with a permissive [MIT](https://github.com/nwoolls/MultiMiner/blob/master/LICENSE) license. Whether helping with features, bugs, or documentation, forking and contributing to MultiMiner is always welcome and encouraged.

The [source code](http://source.multiminerapp.com/) for MultiMiner is publicly available and regularly updated. You can download and compile the source code for MultiMiner using any of the following free tools:

* [Visual Studio Express for Desktop](http://www.visualstudio.com/products/visual-studio-express-vs)
* [Xamarin Studio](https://xamarin.com/studio)
* [MonoDevelop 4.0](http://monodevelop.com/)

<img src="http://www.multiminerapp.com/Images/Screens/Development%20-%20Collage.png" width="600" >

# Source Code

The source code for MultiMiner is structured in such a way that makes it easy to use and [re-use](https://github.com/nwoolls/MultiMiner/wiki/Contributing#libraries) for other projects.

The source on GitHub also includes a simple [example](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.Example) that illustrates the basic functionality such as mining and monitoring progress.

```
//download and install the latest version of BFGMiner
const string executablePath = @"D:\bfgminer\";
const string executableName = "bfgminer.exe";
const string userAgent = "MultiMiner/V3-Example";

//download and install bfgminer from MultiMinerApp.com
List<AvailableMiner> availableMiners = AvailableMiners.GetAvailableMiners(userAgent);
AvailableMiner bfgminer = availableMiners.Single(am => am.Name.Equals(MinerNames.BFGMiner, StringComparison.OrdinalIgnoreCase));

Console.WriteLine("Downloading and installing {0} from {1} to the directory {2}",
    executableName, new Uri(bfgminer.Url).Authority, executablePath);

MinerInstaller.InstallMiner(userAgent, bfgminer, executablePath);
```

<img src="http://www.multiminerapp.com/Images/Screens/MultiMiner%20Example.png" width="600" >

## Libraries

Specific examples of re-usable libraries available with MultiMiner include:

* [Coinbase.com API](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.Coinbase)
* [CoinChoose.com API](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.CoinChoose)
* [CoinWarz.com API](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.CoinWarz)
* [MobileMiner API](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.MobileMiner)
* [NiceHash API](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.NiceHash)
* [BFGMiner/CGMiner RPC API](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.Xgminer.Api)
* [BFGMiner/CGMiner Network Discovery](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.Xgminer.Discovery)
* [Cross-Platform Utilities](https://github.com/nwoolls/MultiMiner/tree/master/MultiMiner.Utility)

These assemblies are Cross-Platform using Mono and testing on Windows, Linux and OS X. They are also compatible with Microsoft .NET 3.5 and up.