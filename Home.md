# FAQ and Launcher Specific Instructions

__Q: BPM won't show the overlay and/or my controller config doesn't work in-game. Help!__

A: Make sure you've checked the following:
1. Double check that you're not using ReShade, MSI Afterburner, Rivatuner Statistics Server (RTSS), or other third-party overlays while you're having trouble with the BPM overlay.
2. If you're using third-party antivirus/antimalware try to add a folder/executable exclusion rule for Steam, the game you're having trouble with, and its launcher (if applicable). If this doesn't work or your antivirus doesn't allow exclusion rules try disabling/uninstalling the offending antivirus/antimalware product and try again.
3. If you're attempting to use a launcher overlay plus Steam's BPM overlay together and you're having difficulty getting both to work at the same time - or are experiencing crashes - you may, unfortunately, have to disable the third-party launcher overlay.

---

__Q: I'm using an AMD GPU and I'm having trouble getting the Origin/UPlay overlay to work with Steam's overlay. How can I fix this?__

A: Disable the ```AMD External Events Utility``` service in Task Manager or the system services dialog (```services.msc```).

Be aware that there is a tradeoff for this: _**FreeSync support will not work if the ```AMD External Events Utility``` service is not running.**_

---

__Q: Can I use a launcher that authenticates the game using a token (ex: Escape from Tarkov and some MMORPGs) with OSOL?__

A: As of v1.06h, sometimes this will work as long as the launcher/game fulfills certain requirements:

1) If the game has a launcher it must be a different (separate) executable from the game
2) Games that do not have a launcher that require authentication in-game will **NOT** work with this method
3) The launcher must copy its token as a commandline string tacked onto the valid game executable (you can view this in Windows Task Manager by adding a "Command line" column in the Details tab by right-clicking the sortable column header)

If the launcher meets these requirements you can do the following to enable ```CommandlineProxy```:

1) Set the OSOL INI option ```CommandlineProxy=True```
2) Launch and exit the launcher and game once via OSOL
3) Check the OSOL INI's ```DetectedCommandline``` to make sure the token was properly copied
5) Launch OSOL to double check that the game will launch properly with the copied token

One caveat to this method is that in order for OSOL to pick up a new token you will need to remove the contents of the ```DetectedCommandline``` option and relaunch once to copy the new token from the launched game arguments.

---

__Q: Can I use emulators with OSOL to run support utilities or master launchers through Steam?__

A: Yes! As of v1.06e you can simply add your support utility as the launcher executable (very important!) and the master launcher as the game executable.

An example of this would be Cemu and [Steam Controller Gyro for CemuHook (by FrogTheFrog)](https://github.com/FrogTheFrog/steam-gyro-for-cemuhook); simply set ```Steam Gyro For Cemuhook.exe``` as the launcher executable, and ```Cemu.exe``` as the game executable with the appropriate arguments for your game. OSOL will manage the support utility before and after the game is launched/exited.

---

__Q: How do I launch Rainbow Six: Siege with BattleEye through OSOL?__

A: It should only take a few simple steps:
1. Make sure you're using at least [OSOL v1.06a](https://github.com/WombatFromHell/OriginSteamOverlayLauncher/releases)
2. Setup OSOL normally, selecting your `RainbowSix_BE.exe` executable, then change the `MonitorPath` in the INI to the path of `RainbowSix.exe`
3. Run OSOL as you normally would and it should work

Note: This process should also work for any other games that use their own launcher to launch a different executable.

---

__Q: How do I get Uplay and OSOL to work together?__

A: You'll need to point your `LauncherPath` to the file path of `upc.exe` instead of `Uplay.exe` so OSOL can track the UPlay launcher.

---

__Q: How do I get GOG Galaxy, OSOL, and Steam to play nicely with each other?__

A: You'll need to do several things...

1. Set the Launcher and Game EXE paths as normal (using `GalaxyClient.exe` as the launcher in this case)
2. Set your `LauncherMode=LauncherOnly` in the OSOL ini file (created in the directory with the OSOL exe after running for the first time)
3. Grab the GOG `gameId` (without [ and ] brackets) from the first line of `goglog.ini` in the root directory of your installed GOG game
4. Change your `LauncherArgs` to look something like this: `LauncherArgs=/command=runGame /gameId=1495134320 /path=D:\Games\GOG Games\The Witcher 3 Wild Hunt GOTY\bin\x64\witcher3.exe`

---

__Q: I can't get Destiny 2 to work with Steam using OSOL! What gives?__

A: By design, Destiny 2 blocks all attempts by third party software to hook an overlay into it including Steam's Big Picture Mode. You must use either [GloSC](https://alia5.github.io/GloSC/) or a Desktop configuration (in BPM or Steam controller settings) in order to control Destiny 2 with your Steam Controller or Steam Input supported device.

Assuming you're using GloSC (highly recommended for Destiny 2):
  - Simply setup OSOL as normal following the normal instructions (plus the instructions below)
  - Add OSOL to GloSC as if it were a game
  - Use GloSC to add the newly created profile to Steam
  - Launch the Destiny 2 OSOL shortcut from Steam as you would any other game

If you're using a Desktop config:
  - Customize your Desktop config with the keyboard & mouse bindings for Destiny 2
  - Simply setup OSOL as normal following the normal instructions (plus the instructions below)
  - Launch the Destiny 2 OSOL shortcut from Steam as you would any other game

---

__Q: How do I get Battle.net games like Destiny 2, Overwatch, and Diablo III to work with OSOL and Steam?__

A: You'll need to modify `LauncherMode` in the INI:

1. Make sure you're using the right Launcher EXE (`Battle.net.exe` in this case)
2. Set your `LauncherMode=URI` in the OSOL ini file
3. Change your `LauncherURI` to one of the following strings:

| Game                 | LauncherURI      |
| -------------------- | ---------------- |
| Heroes of the Storm  | battlenet://hots |
| World of Warcraft    | battlenet://wow  |
| Hearthstone          | battlenet://hs   |
| Starcraft 2          | battlenet://sc2  |
| Starcraft Remastered | battlenet://scr  |
| Overwatch            | battlenet://ow   |
| Diablo 3             | battlenet://d3   |
| Destiny 2            | battlenet://DST2 |

---

__Q: GOG Galaxy doesn't cloud sync my game saves when I'm launching from OSOL. What gives?__

A: This is an intentional feature in GOG Galaxy; if an executable is running inside the game directory it will not cloud sync. The solution is to not put the OSOL exe inside the directory of the Game exe when launching it from GOG Galaxy through OSOL.

---

__Q: How can I stop OSOL from restarting my launcher?__

A: Go into your OSOL INI file and change ```ReLaunch=True``` to ```ReLaunch=False```

---

__Q: How can I stop OSOL from killing my launcher when the game exits?__

A: Go into your OSOL INI file and change ```DoNotClose=False``` to ```DoNotClose=True```

---

__Q: Is there a way to run a command before and/or after a game is launched through OSOL?__

A: Yes, there is, in the OSOL ini file you'll find four lines for `PreLaunchExec` and `PostGameExec`. They will call a command before the Game is called and after the Game exits (before the launcher is closed).

**NOTE:** As of v1.06j you can now choose whether to run ```PreLaunchExec``` and ```PostGameExec``` with elevated privileges by changing ```ElevateExternals``` in the INI.

---

__Q: Can I adjust the waiting period in OSOL so my game saves will sync before the launcher is closed?__

A: Yes, there is a line in the OSOL ini for this: `PostGameWaitTime` and it adjusts in seconds. You'll most likely want it set to 30 seconds or more depending on the speed of your internet connection.

---

__Q: I have an older machine and OSOL tries to launch the game before the launcher has loaded. How do I prevent this?__

A: You can adjust OSOL's launching timeouts in the OSOL ini. There are two you'll want to change: `PreGameOverlayWaitTime` and `PreGameLauncherWaitTime`. Simply increase them (in seconds) until the problem goes away.