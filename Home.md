# FAQ and Launcher Specific Instructions

__Q: How do I get GOG Galaxy, OSOL, and Steam to play nicely with each other?__

A: You'll need to do several things...
1. Set the Launcher and Game EXE paths as normal (using `GalaxyClient.exe` as the launcher in this case)
2. Set your `LauncherMode=LauncherOnly` in the OSOL ini file created after running OSOL for the first time
3. Grab the GOG `gameId` from the `goglog.ini` in your installed game directory's first line (without [ and ] brackets)
4. Change your LauncherArgs to look something like this: `LauncherArgs=/command=runGame /gameId=1495134320 /path=D:\Games\GOG Games\The Witcher 3 Wild Hunt GOTY\bin\x64\witcher3.exe`
---
__Q: How do I get Battle.net games like Destiny 2, Overwatch, and Diablo III to work with OSOL and Steam?__

A: This is very similar to the above solution, but slightly different...
1. Make sure you're using the right Launcher EXE (`Battle.net.exe` in this case)
2. Set your `LauncherMode=LauncherOnly` in the OSOL ini file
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
| Destiny 2            | battlenet://dst2 |
