# Sponge Launcher

<img src="art/sponge.svg" width="64" height="64" alt="">

Sponge Launcher lets you play the Game Boy Advance version of *SpongeBob SquarePants: SuperSponge* on Windows and Linux. On first launch, it imports the game data from your own compatible ROM. After that, you can put the ROM away and play offline.

| Platform | Download |
| --- | --- |
| Windows 10 or 11, 64-bit | [Windows ZIP](https://github.com/kanaxia/sponge-launcher/releases/latest/download/Sponge-Launcher-Windows.zip) |
| Linux, x86-64 with Flatpak | [Linux ZIP](https://github.com/kanaxia/sponge-launcher/releases/latest/download/Sponge-Launcher-Linux.zip) |

[Release notes](https://github.com/kanaxia/sponge-launcher/releases/latest)

## Getting started

Use an unmodified USA/Europe ROM of the GBA game as a `.gba` file. If it's in an archive, extract it first.

### Windows

1. Right-click the Windows ZIP and choose **Extract All**.
2. Put your `.gba` file next to `Sponge Launcher.exe` in the extracted folder.
3. Open `Sponge Launcher.exe`. Keep the resulting `game-assets.dat` beside it for future sessions.

Windows requires the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

### Linux

1. Extract the Linux ZIP.
2. Open a terminal in the extracted folder and run:

   ```sh
   flatpak install --user -y ./Sponge-Launcher.flatpak
   ```

3. Open **Sponge Launcher** from your app menu.
4. Choose your `.gba` file when prompted.

If you need Flatpak, use the [setup guide for your distribution](https://flatpak.org/setup/). The first install may download the shared GNOME runtime. Stay online for that step. The included `README.txt` covers Steam Deck, controllers, and updates.

<details>
<summary>Check your ROM or move a save</summary>

The supported ROM is 4,194,304 bytes. Its SHA-256 fingerprint is `e4e37b9b4213ffd3f309dcf418d0dbe191f2aac4674d90de7b2214df802b8cf0`.

On Windows, close the game and take your `save` folder with you when you update or move the launcher. You can copy `game-assets.dat` or import your ROM again. On Linux, installing an update keeps your saves and imported game data. Each download's `README.txt` lists its save location and controls.

</details>

## About the project

I grew up playing *SuperSponge* on the Game Boy Advance and wanted to keep that version easy to come back to. The levels and music are the ones I remember. You can use a controller or play fullscreen, and clearing a level saves your progress. **Continue** brings you back to the stage you reached, with earlier stages available to replay.

Sponge Launcher is an independent project by Kanaxia. Climax developed the original GBA game, and THQ published it in 2001. The original game belongs to its respective rights holders. Please keep your ROM and imported game data private.

Generative AI assisted development, review, and testing. The [sponge icon](art/LICENSE.txt) is from Google’s Noto Emoji project. Full third-party notices are included in both downloads.
