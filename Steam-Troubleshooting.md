# Steam Overlay Troubleshooting and Tips

__Q: BPM won't show the overlay and/or my controller config doesn't work in-game. Help!__

A: Make sure you've checked the following:
1. Double check that you're not using ReShade, MSI Afterburner, Rivatuner Statistics Server (RTSS), or other third-party overlays while you're having trouble with the BPM overlay.
2. If you're using third-party antivirus/antimalware try to add a folder/executable exclusion rule for Steam, the game you're having trouble with, and its launcher (if applicable). If this doesn't work or your antivirus doesn't allow exclusion rules try disabling/uninstalling the offending antivirus/antimalware product and try again.
3. If you're attempting to use a launcher overlay plus Steam's BPM overlay together and you're having difficulty getting both to work at the same time - or are experiencing crashes - you may, unfortunately, have to disable the third-party launcher overlay.

---

__Q: I'm using an AMD GPU and I'm having trouble getting the Origin/UPlay overlay to work with Steam's overlay. How can I fix this?__

A: Disable the ```AMD External Events Utility``` service in Task Manager or the system services dialog (```services.msc```).

Be aware that there is a tradeoff for this: _**FreeSync support will not work if the ```AMD External Events Utility``` service is not running.**_