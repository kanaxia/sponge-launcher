# <img src="art/sponge.svg" width="36" height="36" alt=""> Sponge Launcher

I grew up playing *SpongeBob SquarePants: SuperSponge* on the Game Boy Advance. Sponge Launcher is a port of it for Windows and PortMaster handhelds with some extra features.

**[Download Sponge Launcher 2.0.1 for Windows](https://github.com/kanaxia/sponge-launcher/releases/download/v2.0.1/Sponge-Launcher-2.0.1-Windows-x64.zip)** &nbsp; · &nbsp; Windows 10 or 11 (64-bit) &nbsp; · &nbsp; 1.1 MB

**[Download Sponge Launcher 2.0.1 for PortMaster](https://github.com/kanaxia/sponge-launcher/releases/download/v2.0.1/spongelauncher.zip)** &nbsp; · &nbsp; ARM handhelds (32-bit and 64-bit) &nbsp; · &nbsp; 542 KB

## Getting started

You’ll need an unmodified `.gba` file from your own US or European Game Boy Advance cartridge. The game isn’t included.

### Windows

1. Extract the ZIP to a folder you can write to.
2. Open **Sponge Launcher.exe** and choose your `.gba` file, or drag it onto the launcher.

The launcher keeps a copy of your game in `cartridge.dat` so you can go straight to the title screen next time. Keep that file private. The executable is unsigned, so Windows may display a warning.

### PortMaster

1. Install `spongelauncher.zip` through PortMaster.
2. Open the `ports` folder containing `Sponge Launcher.sh` and copy your uncompressed `.gba` file into **`spongelauncher/roms/`**. This is Sponge Launcher’s own folder, separate from the main ROMs folder on your microSD card.
3. Launch **Sponge Launcher** from your device’s Ports menu.

## Display and controls

Most aspect ratios are supported. If you remember the game a particular way, turn on **Letterbox** for the original framing. You can switch it on and off from **Pause → Display Options** during a level.

On Windows, press **F11** to switch between fullscreen and a window. **Controller Options** shows the bindings for your keyboard or controller. The included **README.txt** covers the rest.

On PortMaster, you can swap A and B by setting **Layout** to **B** in **Controller Options**. This swaps jump and fire during play and confirm and back in menus. Press left or right on the heading to see the GBA button names.

## About the project

Sponge Launcher is an unofficial project by Kanaxia. It is unaffiliated with and has no endorsement or sponsorship from Nickelodeon, Paramount, THQ, or the original developers. Stephen Hillenburg created *SpongeBob SquarePants*. Climax Development Ltd. developed the original game, published by THQ Inc. in 2001.

The original game’s graphics, audio, and other game data come from your copy and stay on your device. Please share the release link and keep your ROM, imported data, and saves private.

The launcher icon is adapted from Google’s Noto Emoji artwork. Generative AI assisted with development, review, and testing. Each download includes the applicable third-party notices. [Icon attribution and license](art/LICENSE.txt)

If something goes wrong, tell me what system you’re using and what you saw. The exact wording of an error is especially helpful. [Report an issue](https://github.com/kanaxia/sponge-launcher/issues/new) · [Release notes](https://github.com/kanaxia/sponge-launcher/releases/tag/v2.0.1)
