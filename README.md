# Die Hard Trilogy VR

![Die Hard Trilogy VR](docs/images/header.jpg)

The 1996 PC game, fully decompiled and rebuilt in C, then brought into VR by Game Or Die. All three games: Die Hard, Die
Harder, and Die Hard with a Vengeance. Clear Nakatomi Plaza floor by floor, aim with your own hand at the airport, and
race bombs across New York from behind the wheel. No headset? All three play on the monitor too.

## What you need

- Windows 10 or 11, and for VR a PC VR headset (SteamVR, Virtual Desktop, Quest Link or any OpenXR runtime).
- The game runs on the PC. It does not install on a headset by itself.
- Your own copy of Die Hard Trilogy for PC, the 1996 CD for Windows 95. It is not included.
  - The CD itself, or an image of it: .mds/.mdf, .cue/.bin, .ccd/.img or .iso. An .iso has no CD music.
  - The PlayStation and Saturn versions do not work.

## Install

**The easy way:** download **[Die Hard Trilogy VR Installer.exe](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/latest/download/Die.Hard.Trilogy.VR.Installer.exe)**,
double-click it and press **INSTALL**.

Or by hand: download `Die-Hard-Trilogy-VR-1.0.1-PCVR.zip` from the [latest release](https://github.com/GameOrDie007/Die-Hard-Trilogy-VR/releases/latest),
unzip it, and double-click `Setup.bat`. Setup installs the game for you (no administrator) and looks for your disc in the
CD drive and the usual places: your Desktop, Documents and Downloads (OneDrive too), your Games folder and the top of each
drive. If it does not find it, drag the disc image onto the window. It makes a desktop shortcut and, if you want, a Steam
library entry.

VR starts by itself when a headset is on.

The game's folder is portable: your saves and settings are kept inside it, so you can copy it to another drive or PC.
To remove the game, run `Uninstall.bat` in its folder (your saves stay).

## Playing in VR

- The main menu is McClane's desk, with the game running on his monitor. Use the stick and A, or hold the right grip to
  point and pull the trigger. The things on the desk work too: the globe picks the game, the manual opens.
- **Die Hard:** the left stick walks and steps sideways, the right stick turns, the right trigger fires, the left trigger
  throws a grenade, A jumps, the grips roll.
- **Die Harder:** the crosshair goes where your right hand points. The right trigger fires, A reloads. Or reload by
  hand: hold the free hand's grip at your belt and bring the magazine to the gun.
- **Die Hard with a Vengeance:** the left stick steers, the right trigger is the gas, the left trigger the brake.
- Hold both grips for a second to recenter.
- Click the right stick for Game Or Die Options: save states, comfort, graphics, controls and more.
- Hold both palms up together and the Game Tome opens: the 1996 manual as a book, with a page for every button.

On the monitor: an Xbox pad with modern two-stick controls, or the keyboard. F1 or the pad's Back button opens the options.
The two controls pictures in the download show every key and button.

## What's in it

- Save states: four slots for each game, plus an autosave every five minutes and at each level's start.
- High resolution 3D, wide screen, and steady textures. Everything original gives you the 1996 picture back.
- Every button can be changed, for the VR controllers, the pad and the keyboard, in each game.
- In VR, a red flare shows which side a hit came from.
- Game speed, fast-forward, photo mode, and left-handed play (Leftorium).
- The CD's own music, from your disc.
- Your own textures, sounds and music, from a mods folder.

A save state loads only in the version that made it, so finish a run before you update.

Played on a Steam Frame, from a PC. Other PC VR headsets should work too; they have not been tried.

## For tools and hubs

`Setup.bat -Quiet -Json [-Detect | -Uninstall | -Collect] [-GamePath "<drive, image or folder>"] [-InstallPath <folder>]
[-NoShortcuts] [-AddToSteam | -NoSteam] [-CloseSteam]`. Exit codes: 0 done, 1 no disc found, 2 error. The installed
version is in `version.txt` in the game's folder.

## Support

Something went wrong? Run `Collect logs.bat` in the game's folder and send in the zip it makes, on
[Discord](https://discord.gg/tZdccWFpAc) or as an issue here, and say what happened.

Mods are always free. If you'd like to support more ports: https://patreon.com/GameOrDie

## License

Free to play; all rights reserved by Game Or Die (see LICENSE). Die Hard Trilogy and its name belong to their owners.
Other people's parts keep their own licenses, which are in the download.
