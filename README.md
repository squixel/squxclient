# squxclient

A fast, glass-themed Minecraft launcher for Windows. Plays **Minecraft 26.4 with Fabric** and installs mods from Modrinth.

It's a native app written in Rust, with no built-in web browser, so it opens in well under a second.

## Download

**[⬇ Download the installer (squxclient-setup.exe)](https://github.com/squixel/squxclient/releases/latest/download/squxclient-setup.exe)**

This always gets the newest version. Every release is also on the **[Releases page](https://github.com/squixel/squxclient/releases)**:

- **`squxclient-setup.exe`** (or `squxclient_<version>_x64-setup.exe`, the same file): the installer. Recommended, because it keeps itself up to date.
- **`squxclient.exe`**: the app on its own, if you'd rather run it without installing. It doesn't auto-update.

## Install

1. Run **`squxclient-setup.exe`**.
2. If Windows shows "Windows protected your PC", click **More info → Run anyway**. This appears because the app isn't code-signed.
3. Click through the installer. It adds Start menu and desktop shortcuts.

No admin rights are needed; it installs just for you. Minecraft and Java are downloaded automatically the first time you play.

### Already have Epic Client or an older squxclient?

Just open it and click **Update & restart** when it offers the update, or run the installer above. Your instances, worlds, mods, accounts and settings are kept. The old Epic Client install is removed automatically.

## Updates

The installed launcher checks for a new version every time it starts and asks before updating. Updates are signed, and the launcher only installs ones signed with the squxclient release key.

## Features

- Multiple instances, each with its own worlds, mods and settings
- Copy resource packs, settings, shader packs and servers between instances
- Search Modrinth and install Fabric mods along with the mods they need
- Enable, disable, update and remove mods
- Offline and Microsoft accounts
- Live game log and crash alerts
- A customizable accent colour

## Good to know

- Your data lives in `%APPDATA%\squxclient`. Uninstalling keeps it.
- If your antivirus slows the first launch, add `%LOCALAPPDATA%\squxclient\squxclient.exe` as an exception.
