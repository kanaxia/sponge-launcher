# Sponge Launcher for Linux

**[Download version 1.1.2](https://github.com/kanaxia/sponge-launcher/releases/download/v1.1.2/Sponge-Launcher-Linux.zip)** · x86-64 Flatpak

## Install and play

1. Extract the ZIP. If your software manager opens local Flatpak bundles, double-click **Sponge-Launcher.flatpak** and choose **Install**. If Flatpak isn’t set up yet, follow the [guide for your distribution](https://flatpak.org/setup/).
2. Open **Sponge Launcher** from your app menu. On the first launch, select your own unmodified USA/Europe `.gba` copy of *SpongeBob SquarePants: SuperSponge*. Extract it first if it’s in an archive.
3. Once the game opens, you can put the ROM away. The app keeps its imported game data and plays offline.

Stay online during installation so Flatpak can fetch the shared runtime if it’s missing. If your software manager doesn’t offer to install the bundle, open a terminal in the extracted folder and run:

```sh
flatpak install --user ./Sponge-Launcher.flatpak
```

**Steam Deck.** Install the bundle and select your ROM in Desktop Mode. To play from Gaming Mode, open Steam, choose **Add a Non-Steam Game**, and select **Sponge Launcher**.

## Playing

This edition uses the original 3:2 frame. Press **F11** or **Alt+Enter** to switch between a window and fullscreen. For crisp, evenly sized pixels, turn on **Integer Scale** in the main menu’s **Display Options**.

| Action | Keyboard | Controller · Type A |
| --- | --- | --- |
| Move | Arrows or WASD | D-pad or left stick |
| Jump | Space | Bottom face button |
| Fire | J | Left face button |
| Use tool | K | Top face button or right trigger |
| Show status | Q | Left shoulder |
| Pause | Esc or Enter | Start |

On the default keyboard layout, Space or Enter confirms in menus and Esc goes back. **Controller Options** shows your bindings. Choose **Type B** to swap jump and fire. If a controller isn’t detected, check the Flatpak troubleshooting instructions in the download.

## Progress and updates

Progress saves after you clear a level. **Quit Level** returns to level select. When you come back to the game, **Continue** starts at the beginning of your saved level.

To update, close the game and install the new bundle the same way. Flatpak keeps the imported data and your progress. To make a backup, close the game and copy `~/.var/app/io.github.kanaxia.SpongeLauncher/data/Sponge Launcher/`. Keep the app data if your software manager asks about it during removal.

If your ROM isn’t recognized, check the file itself. The supported dump is 4,194,304 bytes with SHA-256 `e4e37b9b4213ffd3f309dcf418d0dbe191f2aac4674d90de7b2214df802b8cf0`. Its filename can vary.

[Back to Sponge Launcher](../README.md)
