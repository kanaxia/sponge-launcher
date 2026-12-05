# Sponge Launcher

<img src="art/sponge.svg" width="64" height="64" alt="">

Sponge Launcher lets you play the Game Boy Advance version of *SpongeBob SquarePants: SuperSponge* on Windows. It uses a ROM from your own cartridge to import the original game data on your PC the first time you open it.

**[Download for Windows](https://github.com/kanaxia/sponge-launcher/releases/latest/download/Sponge-Launcher-Windows.zip)** · [Release notes](https://github.com/kanaxia/sponge-launcher/releases/latest)

## Getting started

You'll need a 64-bit PC running Windows 10 or 11 with the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). Use an unmodified USA/Europe ROM of the GBA game as a `.gba` file. If it's in an archive, extract it first.

1. Right-click the launcher ZIP and choose **Extract All**.
2. Put your `.gba` file next to `Sponge Launcher.exe` in the extracted folder.
3. Open `Sponge Launcher.exe`. The first run imports the game data into `game-assets.dat`.

Once the game opens, you can put the ROM away. Keep `game-assets.dat` beside the launcher for future sessions.

<details>
<summary>Check your ROM or move a save</summary>

The supported ROM is 4,194,304 bytes. Its SHA-256 fingerprint is `e4e37b9b4213ffd3f309dcf418d0dbe191f2aac4674d90de7b2214df802b8cf0`.

To move to a new folder or update the launcher, close the game and take your `save` folder with you. You can also copy `game-assets.dat` or import your ROM again. See `README.txt` in the download for controls and the alternate save location.

</details>

## About the project

I grew up playing *SuperSponge* on the Game Boy Advance and wanted to keep that version easy to come back to. The levels and music are the ones I remember. On Windows you can use a controller or play fullscreen, and clearing a level saves your progress. **Continue** brings you back to the stage you reached, with earlier stages available to replay.

Sponge Launcher is an independent project by Kanaxia. Climax developed the original GBA game, and THQ published it in 2001. The original game belongs to its respective rights holders. Please keep your ROM and imported game data private.

Generative AI assisted development, review, and testing. The [sponge icon](art/LICENSE.txt) is from Google’s Noto Emoji project. Full third-party notices are in the Windows download.
