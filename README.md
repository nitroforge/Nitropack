<p align="center">
  <img src="banner.webp" alt="Mario Kart Nitro" width="1000">
</p>

<p align="center">
  <b>112 custom tracks, new characters with their own voices, and its own menus.</b><br>
  A free mod for Mario Kart Wii, for Windows with Dolphin and for the Wii.
</p>

## Download

You do not need to download this repository. Both launchers get the mod from here and keep it up to date.

| You play on | Download | What it does |
|---|---|---|
| **Windows** | [Windows launcher](https://github.com/nitroforge/NitroLauncher/releases/latest) | Sets up the mod in Dolphin and starts the game |
| **Wii** | [SD card pack](https://github.com/nitroforge/Nitropack/releases/latest/download/MarioKartNitro.7z) | The whole mod in one file, ready for the SD card |
| **Wii Menu** | [Channel (.wad)](https://github.com/nitroforge/Nitropack/releases/download/wii-pack/MarioKartNitro.wad) | Downloads the mod to the SD card on the console |
| **Homebrew Channel** | [App](https://github.com/nitroforge/Nitropack/releases/download/wii-pack/MarioKartNitro-App.zip) | The same launcher without installing a channel |

You need your own copy of Mario Kart Wii from Europe, America or Japan.

## Installation on the Wii

Your Wii needs the Homebrew Channel. If you do not have it yet, follow [wii.hacks.guide](https://wii.hacks.guide/).

1. Use an SD card with at least 8 GB, formatted as FAT32.
2. Download [MarioKartNitro.7z](https://github.com/nitroforge/Nitropack/releases/latest/download/MarioKartNitro.7z) and unzip everything to the root of the card.
   Windows 11 opens the file by itself, for older versions use [7-Zip](https://www.7-zip.org/).
3. Put the card and your disc into the console.
4. Open **Mario Kart Nitro** in the Homebrew Channel and choose **Play**.

At the first start, the app asks if you want **Mario Kart Nitro** on your Wii Menu and installs the channel for
you. You can also do that later in the settings. The channel always opens the newest version from the SD card.

## Saves and your own files

On the Wii, the launcher uses the Mario Kart Wii licences of your console, and your progress is saved there.
Before the first start it puts a copy of your save on the SD card
(`riivolution/save/NitroWFC/RMC?/wii-backup.dat`). In Dolphin, the mod starts with a copy of your save and
keeps its own from then on. Put your own music or models into `MarioKartNitro_Test/My Stuff`. Updates never touch the save or this folder.
Everything else in `MarioKartNitro_Test` on the SD card is kept the same as here, so other files in it get deleted.

<details>
<summary><b>What is in this repository</b></summary>

| Path | Content |
|---|---|
| `MarioKartNitro_Test/Tracks` | Custom tracks |
| `MarioKartNitro_Test/Characters` | Characters, karts, bikes and voices |
| `MarioKartNitro_Test/CTBRSTM`, `sound` | Music and sound |
| `MarioKartNitro_Test/Assets`, `MenuRace`, `Scene`, `Model` | Menus and race screens |
| `MarioKartNitro_Test/Binaries` | Game code and settings |
| `riivolution` | Riivolution patch |
| `apps/nitro` | Wii launcher |
| `MKNitroFont` | Font of the mod |

Both launchers read this repository directly: every push is an update. They compare the files with the ones the
player has, load what is new or changed, and delete what is not here any more.

New players on the Wii get most files from two large ones in the release
[wii-pack](https://github.com/nitroforge/Nitropack/releases/tag/wii-pack), which is much faster.

</details>

## Credits and license

Voice authors are listed in `MarioKartNitro_Test/Characters/VariantSound/LICENSE.txt`. Track authors are shown
in the game. The models of Metal Mario and Gold Mario are from Mario Kart Tour, ripped by Ziella and Centrixe the
Dodo for The Models Resource. The repository uses the [GPL v3](LICENSE).

Questions or bugs? Come to the [Discord server](https://discord.gg/AhkHNPG65G).

Mario Kart Nitro is a free fan project and is not made or supported by Nintendo.
