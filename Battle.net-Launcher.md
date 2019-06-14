__Q: How do I get Battle.net games like Destiny 2, Overwatch, and Diablo III to work with OSOL and Steam?__

A: Follow the normal instructions for using OSOL then double check the following:

* Make sure you're using the right `LauncherPath` executable (`%PROGRAMFILES(X86)%\Battle.net\Battle.net.exe` by default)
* Change your `LauncherArgs` in the OSOL .ini (found in the directory you ran OSOL from) to one of the following strings:

| Game                 | LauncherArgs         |
| -------------------- | -------------------- |
| Heroes of the Storm  | --exec="launch Hero" |
| World of Warcraft    | --exec="launch WoW"  |
| Hearthstone          | --exec="launch WTCG" |
| Starcraft 2          | --exec="launch S2"   |
| Starcraft Remastered | --exec="launch S1"   |
| Overwatch            | --exec="launch Pro"  |
| Diablo 3             | --exec="launch D3"   |
| Destiny 2            | --exec="launch DST2" |
| CoD:BO4              | --exec="launch VIPR" |

---
__Q: I can't get controller input in Destiny 2 to work with Steam using OSOL!__

A: By design, Destiny 2 blocks all attempts by third party software to hook an overlay into it including Steam's Big Picture Mode. You must use either [GloSC](https://alia5.github.io/GloSC/) or a Desktop configuration (in BPM or Steam controller settings) in order to control Destiny 2 with your Steam Controller or Steam Input supported device.

Assuming you're using GloSC (highly recommended for Destiny 2):
  - Simply setup OSOL as normal following the normal instructions (plus the instructions above)
  - NOTE: Make sure to select the path to `Destiny 2.exe` for `GamePath` -not- the Destiny 2 launcher!
  - Add OSOL to GloSC as if it were a game
  - Use GloSC to add the newly created profile to Steam
  - Launch the Destiny 2 OSOL shortcut from Steam as you would any other game

If you're using a Desktop config:
  - Customize your Desktop config with the keyboard & mouse bindings for Destiny 2
  - Simply setup OSOL as normal following the normal instructions (plus the instructions above)
  - Launch the Destiny 2 OSOL shortcut from Steam as you would any other game