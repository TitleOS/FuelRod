# FuelRod

FuelRod runs your Xbox 360 and original Xbox games through Microsoft's backward-compatibility emulator, on an Xbox One
devkit or a Windows PC.

The [releases](https://github.com/TitleOS/FuelRod/releases) hold four templates, each an emulator package with no game
in it. [DurangoNuclearReactor](https://github.com/TitleOS/DurangoNuclearReactor) translates your game and puts it in
one.

| Template | Games | Runs on |
|---|---|---|
| `FuelRod-Sideload` | Xbox 360 | Xbox One devkit |
| `FuelRod-Sideload-PC` | Xbox 360 | Windows |
| `FuelRod-Sideload-OG` | Original Xbox | Xbox One devkit |
| `FuelRod-Sideload-OG-PC` | Original Xbox | Windows |

## Setup

1. Install Python 3.12 or newer, Rust and an x86-64 GNU `objdump`.
2. For Windows, install the Xbox app too. It adds Gaming Services, which the emulator needs.
3. For the Xbox One, install the Microsoft GDK too. 360 games there also need MSVC 14.29.
4. Unpack the template and DurangoNuclearReactor side by side in one folder. `Emu.exe` should be right inside the
   template's folder:

       FuelRod\
         DurangoNuclearReactor\
         FuelRod-Sideload-PC\

You bring your own games, extracted to a folder. 360 games also need a 360 profile, because they can't save without
one. Copy yours from a 360's hard disk or USB stick: `Content\<XUID>\FFFE07D1\00010000\<XUID>`.

Run the commands below in the `DurangoNuclearReactor` folder.

For deploying a FuelRod package to a Xbox ERA Kit, you will need a GDK(X). I specifically used version 19401.6078 for myself, development & testing. You can obtain this, or any other version thanks to [rg-adguard](https://files.rg-adguard.net/files/201d9012-cee0-b88c-e66e-4a9d98bc9acd)

`xbapp` and `xbconnect` are in the GDK's `bin` folder. Point them at your devkit once, with `xbconnect <kit IP>`.

## Xbox 360 on Windows

    python tools\make_game.py --pc ..\360\MyGame\default.xex --profile <file>

Then run `Emu.exe` in the new `FuelRod-Sideload-PC-<title ID>` folder.

## Xbox 360 on Xbox One

Copy the game to `FuelRod-Sideload\Games\MyGame` first.

    python tools\make_game.py ..\FuelRod-Sideload\Games\MyGame\default.xex --profile <file>
    xbapp deploy ..\FuelRod-Sideload

Then start "FuelRod <game>" from the kit's home screen.

## Original Xbox on Windows

    python tools\make_game.py --og ..\OG\MyGame --package ..\FuelRod-Sideload-OG-PC

Then run `Emu.exe` in the new `FuelRod-Sideload-OG-PC-<title ID>` folder.

## Original Xbox on Xbox One

    python tools\make_game.py --og ..\OG\MyGame --package ..\FuelRod-Sideload-OG
    xbapp deploy ..\FuelRod-Sideload-OG-<title ID>

Then start "FuelRod <game>" from the kit's home screen.

## Good to know

- Run one PC game at a time. They share an emulated hard disk.
- On Windows, textures and lighting can take a few seconds to load in.
- If the kit shows "Something went wrong" with 0x80832003, choose Use offline.
- A package made with your profile has that profile in it. Don't share it.

[DurangoNuclearReactor's README](https://github.com/TitleOS/DurangoNuclearReactor#readme) covers title updates, plugins,
sharper graphics and the rest. [FuelRod-Compatibility](https://github.com/TitleOS/FuelRod-Compatibility) lists the games
people have tried, and you can report yours there.
