# Sponge Launcher

<img src="art/sponge.svg" width="64" height="64" alt="">

I grew up playing *SpongeBob SquarePants: SuperSponge* on the Game Boy Advance. I made Sponge Launcher so I could come back to those levels on a bigger screen, pick up a controller, and carry on where I left off. The first time you play, the launcher reads the artwork, music, and other game data from your own cartridge dump. After that, you can put the ROM away and play offline.

| Download | What to expect |
| --- | --- |
| [Windows 1.2.1](https://github.com/kanaxia/sponge-launcher/releases/download/v1.2.1/Sponge-Launcher-Windows.zip) | A portable app for 64-bit Windows 10 and 11. It starts fullscreen on a fresh install and shows more of the level on a wide display. |
| [Linux 1.1.2](https://github.com/kanaxia/sponge-launcher/releases/download/v1.1.2/Sponge-Launcher-Linux.zip) | A Flatpak for x86-64 Linux, including Steam Deck in Desktop Mode. This earlier build plays in the original 3:2 frame, in a window or fullscreen. |

## Getting started

You’ll need your own unmodified USA/Europe `.gba` file. If it’s inside a ZIP or 7z archive, extract it first.

**Windows.** Right-click the download, choose **Extract All**, and put the `.gba` next to `Sponge Launcher.exe`. Open the launcher. It creates `game-assets.dat` in the same folder and uses that file whenever you play again. Keep it beside the executable. If Windows reports a missing runtime, install the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). The launcher is unsigned.

**Linux.** Extract the ZIP and install `Sponge-Launcher.flatpak`. If your software manager handles local Flatpak bundles, you can open the file there. From a terminal in the extracted folder, the install command is

```sh
flatpak install --user ./Sponge-Launcher.flatpak
```

Stay online for installation so Flatpak can fetch the shared runtime if needed. Open **Sponge Launcher** from your app menu and choose your `.gba`. On Steam Deck, do this in Desktop Mode. To play from Gaming Mode afterward, add Sponge Launcher to Steam as a non-Steam game. [Flatpak setup by distribution](https://flatpak.org/setup/)

## Playing on a bigger screen

On Windows, a wider screen lets you see farther into a level while SpongeBob and the platforms keep their proportions. The status panels follow the edges of the view. Title, story, and level-card backgrounds extend around the original artwork, with the action and dialogue still framed in the middle.

If you prefer the handheld framing, turn **Letterbox** on in **Display Options**. That restores the original 240 × 160 composition, including the HUD. **Integer Scale** is a separate choice on both platforms. It enlarges each game pixel by a whole number for crisp edges. Press **F11** or **Alt+Enter** to switch between a window and fullscreen.

Windows 1.2.1 also puts **Display Options** in the pause menu. **Quit Level** takes you back to the main menu. On Linux 1.1.2, display settings are in the main menu and **Quit Level** returns to level select.

## Controls and progress

| Action | Keyboard | Controller (Type A) |
| --- | --- | --- |
| Move | Arrow keys or WASD | D-pad or left stick |
| Jump | Space | Bottom face button |
| Fire | J | Left face button |
| Use tool | K | Top face button or right trigger |
| Show status | Q | Left shoulder |
| Pause | Esc or Enter | Start |

Menus keep the original game’s **A** and **B** prompts. With the default layout, **A** means confirm (Space, Enter, or the bottom face button) and **B** means back (Esc or the right face button). **Options Menu → Controller Options** shows the bindings for your keyboard or connected pad. Choose **Type B** if you prefer to swap jump and fire.

Clearing a level saves your progress. **Continue** starts at the beginning of your saved level, and you can revisit earlier stages. If you quit halfway through a level, you’ll replay that level from the start.

<details>
<summary>Updating or moving your save</summary>

On Windows, close the game and extract the new version into a fresh folder. Copy your old `save` folder and `game-assets.dat` beside the new executable. You can also import the ROM again. A copied save carries over your display preferences, including a previous choice to play in a window. If the launcher’s folder is read-only, look for the save in `%APPDATA%\Sponge Launcher`.

On Linux, installing an update keeps your progress and imported data. To back them up, copy `~/.var/app/io.github.kanaxia.SpongeLauncher/data/Sponge Launcher/` while the game is closed.

</details>

<details>
<summary>Checking a ROM that won’t import</summary>

The supported file is 4,194,304 bytes. Its SHA-256 fingerprint is `e4e37b9b4213ffd3f309dcf418d0dbe191f2aac4674d90de7b2214df802b8cf0`. You can rename the file as long as you keep the `.gba` extension. Patched copies have a different fingerprint.

</details>

## Credits

Sponge Launcher is an independent project by Kanaxia. Climax developed the original GBA game, published by THQ in 2001. The game and its characters belong to their respective owners. Please keep your ROM and imported game data private.

The sponge icon comes from Google’s Noto Emoji project. Generative AI assisted with development, review, and testing. Each download includes credits and third-party license notices. [Icon license](art/LICENSE.txt)

If something goes wrong, tell us which version you ran, your operating system, and what happened. A screenshot of an error message is welcome. Please leave ROMs and imported game data out of reports. [Report an issue](https://github.com/kanaxia/sponge-launcher/issues/new) · [Release history](https://github.com/kanaxia/sponge-launcher/releases)
