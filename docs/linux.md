# Sponge Launcher for Linux

**[Download version 1.3.0](https://github.com/kanaxia/sponge-launcher/releases/download/v1.3.0/Sponge-Launcher-Linux.zip)** · x86-64 Flatpak

## Install and play

1. Extract the ZIP. Open **Sponge-Launcher.flatpak** with Discover, GNOME Software, or another software manager that handles local Flatpaks. Choose **Install**. If your distribution needs Flatpak set up first, follow its [Flatpak setup guide](https://flatpak.org/setup/).
2. Open **Sponge Launcher** from your app menu. Choose your own unmodified USA/Europe copy of *SpongeBob SquarePants: SuperSponge*. If it’s in an archive, extract the `.gba` first. The filename can change.
3. Once the game opens, you can put the ROM away. The launcher keeps the imported data and plays offline.

Stay online for installation in case Flatpak needs to download the shared GNOME runtime. Some software managers install for all users and ask for an administrator password. To install for your own account, open a terminal in the extracted folder and run:

```sh
flatpak install --user ./Sponge-Launcher.flatpak
```

**Steam Deck.** Install the bundle in Desktop Mode and open the launcher there to select your ROM. To play from Gaming Mode, choose **Games → Add a Non-Steam Game to My Library** in Steam, select **Sponge Launcher**, then choose **Add Selected Programs**.

## Picture and sound

A fresh install starts fullscreen. Press **F11** or **Alt+Enter** to switch to a window. The game remembers that choice. The expanded view shows more of each level, keeps the status panels near the edges, and carries the scenery into the margins where the playable map ends.

Open **Display Options** from the Options Menu or while paused. **Letterbox** restores the original 240 × 160 composition, including the status panels. **Integer Scale** enlarges pixels by a whole number in either view and can help if Letterbox stutters. You can switch the **Color Filter** here, too. Linux leaves display synchronization to the desktop. Music and effects have their own settings in **Sound Options**.

## Controls

| Action | Keyboard | Controller · Type A |
| --- | --- | --- |
| Move | Arrows or WASD | D-pad or left stick |
| Jump | Space | Bottom face button |
| Fire | J | Left face button |
| Use tool | K | Top face button or right trigger |
| Show status | Q | Left shoulder |
| Pause | Esc or Enter | Start |

Menus keep the original **A BUTTON** and **B BUTTON** prompts. On the default layout, Space or Enter confirms and Esc or Backspace goes back. On an Xbox or Switch Pro pad, use the buttons marked A and B. On a PlayStation pad, use Cross and Circle.

**Controller Options** shows the bindings for your device. Two names on the Action row mean either button works. **Type B** swaps jump and fire and reverses the two menu buttons.

## Gameplay Options

Open **Options Menu → Gameplay Options**. Both settings start on **Original**. Use the menu’s A button to keep your changes or B to cancel.

| Difficulty | Damage from a hit |
| --- | --- |
| Original | The original game’s damage rules apply. |
| Hard | Twice the usual damage. |
| Harder | Two and a half times the usual damage. |
| Dehydrated | Any damaging hit costs a life. |

Set **HUD Transition** to **Fast** to make the status panels slide in and out twice as quickly. They stay visible for the usual amount of time.

## Progress and updates

Clearing a level saves your progress. **Pause → Quit Level** returns to the main menu. If you leave halfway through a level, **Continue** starts at the beginning of your saved level.

To update from 1.1.2, close the game and install the new bundle the same way you installed the old one. Use the same installation scope (your account or all users) so Flatpak updates the existing copy. Your game data, progress, and fullscreen or window preference carry over.

To back up or move your game, close the launcher and open `~/.var/app/io.github.kanaxia.SpongeLauncher/data/Sponge Launcher/`. Press **Ctrl+H** in your file manager if you can’t see `.var`. Keep `game-assets.dat` and the `save` folder together. These files can also be carried over from Windows.

## If something goes wrong

- **ROM not recognized.** The supported file is 4,194,304 bytes, with SHA-256 `e4e37b9b4213ffd3f309dcf418d0dbe191f2aac4674d90de7b2214df802b8cf0`.
- **Controller not detected.** Check your Flatpak version. Versions before 1.15.6 handle controller permissions differently. The README in the download explains the options for those systems.
- **“Invalid merge-dirs” on Debian 13 or LMDE 7.** Close the failed launch and open the app again. The bundled README has further troubleshooting and instructions for recovering a save or cache.

[Back to Sponge Launcher](../README.md)
