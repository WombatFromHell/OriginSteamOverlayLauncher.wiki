# FAQ and Launcher Specific Instructions

__Q: How do I launch Rainbow Six: Siege with BattleEye through OSOL?__

A: It should only take a few simple steps:
1. Make sure you're using at least [OSOL v1.06a](https://github.com/WombatFromHell/OriginSteamOverlayLauncher/releases/download/v1.06a/OriginSteamOverlayLauncher-v1.06a.zip)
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

A: By design, Destiny 2 blocks all attempts by third party software to hook an overlay into it including Steam's Big Picture Mode. You must use either [GloSC](https://github.com/Alia5/GloSC) or a Desktop configuration (in BPM or Steam controller settings) in order to control Destiny 2 with your Steam Controller or Steam Input supported device.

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

__Q: Is there a way to run a command before and/or after a game is launched through OSOL?__

A: Yes, there is, in the OSOL ini file you'll find four lines for `PreLaunchExec` and `PostGameExec`. They will call a command before the Game is called and after the Game exits (before the launcher is closed).

---

__Q: Can I adjust the waiting period in OSOL so my game saves will sync before the launcher is closed?__

A: Yes, there is a line in the OSOL ini for this: `PostGameWaitTime` and it adjusts in seconds. You'll most likely want it set to 30 seconds or more depending on the speed of your internet connection.

---

__Q: I have an older machine and OSOL tries to launch the game before the launcher has loaded. How do I prevent this?__

A: You can adjust OSOL's launching timeouts in the OSOL ini. There are two you'll want to change: `PreGameOverlayWaitTime` and `PreGameLauncherWaitTime`. Simply increase them (in seconds) until the problem goes away.