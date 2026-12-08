# Sponge Launcher for Windows

**[Download version 1.3.0](https://github.com/kanaxia/sponge-launcher/releases/download/v1.3.0/Sponge-Launcher-Windows.zip)** · 64-bit Windows 10 or 11

## First launch

1. Right-click the ZIP, choose **Extract All**, and open the extracted folder somewhere you can save files.
2. Put your USA/Europe copy of *SpongeBob SquarePants: SuperSponge* (`.gba`) beside **Sponge Launcher.exe**.
3. Open the executable. It imports the game once and creates **game-assets.dat** beside it. Keep those two files together. From then on, you can play without the ROM or an internet connection.

The launcher uses the installed [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). If Windows says it’s missing, install the runtime and reopen the game. The executable is unsigned. If a security policy blocks it, keep your protections on and include the exact message in an issue report.

<details>
<summary>If the launcher can’t find or recognize your ROM</summary>

Extract the `.gba` from any ZIP or 7z archive. Use a single, unmodified copy. The launcher also checks folders named `ROM` or `Setup` beside the executable. Renaming the file is fine as long as the extension stays `.gba`. The supported file is 4,194,304 bytes and has SHA-256 `e4e37b9b4213ffd3f309dcf418d0dbe191f2aac4674d90de7b2214df802b8cf0`.

</details>

## Picture and sound

A fresh install opens fullscreen. **F11** or **Alt+Enter** switches to a window, and the game remembers your choice. Open **Display Options** from the main menu or while paused. The expanded view shows more of a level, keeps the status panels near the visible edges, and carries the backgrounds of title, story, and level cards into the extra space. At the end of a map, the dimmed scenery marks the limit of play.

Turn **Letterbox** on to restore the original 240 × 160 composition, including the status panels. **Integer Scale** enlarges each pixel by a whole number in either view. You can also switch the **Color Filter** or **VSync** on or off. Reopen the game after changing VSync. Music and sound effects have their own controls under **Sound Options**.

## Controls

| Action | Keyboard | Controller · Type A |
| --- | --- | --- |
| Move | Arrows or WASD | D-pad or left stick |
| Jump | Space | Bottom face button |
| Fire | J | Left face button |
| Use tool | K | Top face button or right trigger |
| Show status | Q | Left shoulder |
| Pause | Esc or Enter | Start |

Menus keep the original **A BUTTON** and **B BUTTON** prompts. On the default layout, Space or Enter confirms and Esc or Backspace goes back. On an Xbox pad that’s A and B, on a PlayStation pad it’s Cross and Circle, and on a Switch Pro pad it’s A and B in their usual positions on that controller.

**Options Menu → Controller Options** shows jump, fire, and tool bindings for your input device. Two names on the Action row mean either button works. For example, **Triangle, R2** means Triangle *or* R2. **Type B** swaps jump and fire and reverses the two menu buttons.

## Gameplay Options

Both settings start on **Original**. Choose **Options Menu → Gameplay Options**, make your selection, then use the menu’s A button to keep it or B to cancel.

| Difficulty | What happens when you take a damaging hit |
| --- | --- |
| Original | The original game’s damage rules apply. |
| Hard | Each hit does twice the usual damage. |
| Harder | Each hit does two and a half times the usual damage. |
| Dehydrated | One damaging hit costs a life. |

**HUD Transition** changes how quickly the status panels slide into and out of view. **Fast** doubles their travel speed. They stay visible for the usual amount of time.

## Progress and updates

Clear a level to save your progress. **Pause → Quit Level** takes you to the main menu. If you leave partway through a level, **Continue** starts you at the beginning of your saved level. You can revisit earlier stages or use **Enter A Password** from the main menu.

To update, close the game and extract the new download into a fresh folder. Copy your **save** folder and **game-assets.dat** beside the new executable. The save carries your progress and preferences, including your fullscreen choice. If you only have the save, the launcher can import the ROM again. When the game folder is read-only, look for your save in `%APPDATA%\Sponge Launcher`.

[Back to Sponge Launcher](../README.md)
