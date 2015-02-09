# Console Mode (TUI)

Beginning with version 4.0, MultiMiner includes not only a GUI but also a first class console mode TUI ([Text-based User Interface](http://en.wikipedia.org/wiki/Text-based_user_interface)).

The MultiMiner TUI was designed to allow the full feature-set of MultiMiner to run on low power ARM-based devices such as the Raspberry Pi and BeagleBone Black, where running X Window and a GUI is less desirable.

You can launch *MultiMiner.TUI.exe* either by double-clicking or from the command line. If you are running on Linux or OS X, launch MultiMiner.TUI.exe with the *Mono* command:

#### Linux

```mono ~/MultiMiner/MultiMiner.TUI.exe```

#### OS X

```mono ~/MultiMiner.app/Content/Resources/MultiMiner.TUI.exe```

You will be presented with a screen that closely resembles the full GUI of MultiMiner. Both [Local](https://github.com/nwoolls/MultiMiner/wiki/Local-Devices#local-devices) and [Network Devices](https://github.com/nwoolls/MultiMiner/wiki/Network-Devices#network-devices) are listed on screen with IDs on the left-hand-side to use with commands. In addition, [Notifications](https://github.com/nwoolls/MultiMiner/wiki/Notifications#notifications) will be displayed in the lower-right, as in the GUI.

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/TUI%20Main%20Screen.png)

You can type **help** (and press Return) to get command help in the program. The output will be displayed on the REPL screen. 

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/TUI%20Help.png)

There are several distinct screens in the TUI and you can see their name in the lower-right. Typing the **screen** command allows you to change between screens.

For example, typing ```screen apilog``` will display the API Log screen.

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/TUI%20ApiLog%20Screen.png)

Typing **help** followed by a command name will display help and examples for that specific command.

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/TUI%20Command%20Help.png)

You can use the **set** command to configure MultiMiner via the TUI. Type **set** followed by **help** to display help for the various settings available from the TUI.

![](https://raw.githubusercontent.com/nwoolls/MultiMiner/master/Screenshots/TUI%20Settings.png)

#### Additional Settings

While the most obvious settings are found using the commands within the TUI, some configuration may require editing the XML configuration files for MultiMiner directly. These can be found in the ```~/.config/MultiMiner/``` folder on both Linux and OS X and in ```%appdata%\MultiMiner``` on Windows.