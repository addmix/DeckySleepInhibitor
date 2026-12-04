# Sleep Inhibitor

Sleep Inhibitor is a plugin for Decky Loader which implements missing sleep-inhibition paths so that applications can reliably prevent system sleep.

### How to install

1. Install Decky Loader: https://decky.xyz
2. Download the latest release zip from: https://github.com/addmix/DeckySleepInhibitor/releases
3. Unzip it to the `~/homebrew/plugins` directory and restart Steam

### How this plugin works

Sleep Inhibitor monitors the D-Bus sleep inhibitor paths that aren't implemented by the Steam client, and forwards the requests to the ScreenSaver interface that Steam does implement.

### Compatible applications
- [x] VLC
- [x] Chrome
- [x] Moonfin (Flatpak, via xdg-desktop-portal)
- [x] mpv (Works out-of-the-box with the Flathub build; all other packages require [mpv_inhibit_gnome](https://github.com/Guldoman/mpv_inhibit_gnome))
