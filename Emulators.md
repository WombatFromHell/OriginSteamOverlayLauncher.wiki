# Emulator and Master Launcher instructions

__Q: Can I use emulators with OSOL to run support utilities or master launchers through Steam?__

A: Yes. You can add up to two support utilities as the `LauncherPath` and `PreLaunchExecPath` variables. However, only the `LauncherPath` executable will be tracked/closed automatically when the `GamePath` executable has exited.

(Note for _v1.09f_: There is an outstanding issue with using a blank `LauncherPath` (launching a specific Cemu game for instance). Use the `SkipLauncher=True` variable found in the OSOL .ini as a workaround until this issue is resolved.)

---

__Q: How can I use a pre-game utility like SC Gyro for CemuHook with Cemu?__

A: In the case of FrogTheFrog's Steam Gyro for CemuHook utility, simply follow the normal instructions for OSOL, except choosing the SC for CemuHook utility's `steam-gyro-for-cemuhook.exe` as the `LauncherPath`. Choose your Cemu `GamePath` as normal.

You can also have Cemu auto-start a game upon launch by changing the `GameArgs` in the OSOL .ini to something like: `-g "C:\Games\yourgame.wud" -f`