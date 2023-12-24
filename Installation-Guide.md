# Installation guide
# Downloads
You will need to download the mod and autohotkey.

## Mod links

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2848213069). Will update automatically, can only be used if you own the game on Steam.

[Google Drive download](https://drive.google.com/file/d/1sjD179jgxnDpI6sRNO84-4RAbaQ3WSoM/view?usp=sharing). Use if you own the game on Gamepass or another platform. Will need to re-download with every update.

To ensure the mod works well with the game, we have a premade settings file. It's included in the drive download.

If using Steam, download [pdx_settings here](https://drive.google.com/file/d/12iQnGop10WnQldt74RayC6u7zDPVxllG/view?usp=sharing). 

Place pdx_settings file in Documents\Paradox Interactive\Crusader Kings III

When the mod updates, you won't need to copy pdx_settings again.

## Autohotkey

[Autohotkey downloads](https://github.com/Agamidae/CK3-Autohotkey/releases).

This adds more hotkeys for the game, primarily we need it to dismiss tooltips in the game. But it also speeds up OCR interactions.

There are multiple files in the zip folder. You'll only need one.

Choose Autohotkey.exe if you have a standard English layout keyboard. Run the file while playing CK3, it will only be active in it.

If you have a Spanish-style keyboard where slash isn't near Enter, use Spanish Autohotkey instead.

If you are already using Autohotkey, feel free to use and customize the ahk scripts.

You can move the chosen file wherever is more convenient for you.

## Git

You may also clone this repository, if you're familiar with git, to Documents\Paradox Interactive\Crusader Kings III\mod and use the default CK3-OCR name for the new folder.

Then copy OCR-Support.mod to the \mod folder. It links to CK3-OCR/OCR-Support, so if you rename the folder, change the path in this file too.

This will make it easier to update the mod. The repo includes settings and Autohotkey.

# If not using Steam, copy mod files


Unzip the archive and place OCR-Support folder and OCR-Support.mod to Documents\Paradox Interactive\Crusader Kings III\mod

Create mod folder if it doesn't exist.

Place pdx_settings.txt in the folder above it: Documents\Paradox Interactive\Crusader Kings III

This will ensure good settings for the mod. When the mod updates, you won't need to copy pdx_settings again.


# Enable the mod

There are two methods to enable the mod and launch the game:

## If you downloaded manually and have access to game files

Copy dlc_load.json, included in your download, to Documents\Paradox Interactive\Crusader Kings III

Then launch the game using ck3.exe file in the game directory, binaries folder.
This way we bypass the launcher, which otherwise can be a hassle.

## Using the launcher.

Launch the game from Steam, it will opens the Paradox launcher where we manage mods and DLCs.

First, check if you have link Playsets between DLC and All Installed Mods.

## If you have Playsets in the launcher:

1. Select Playsets.
1. Click Add more Mods, choose Select all, then click Add 1 to playset.
1. Go back to Home, scroll down to the Play button. Below it, it should say Playset Initial Playset. If that's correct, hit Play.
1. If it says Playset None, click the combo box, and select Initial Playset. (scroll with NVDA right or NVDA numpad 6, select with nvda enter or nvda numpad enter.)
1. Then hit Play.


## If you don't have Playsets, you'll need to create one:

1. Scroll down to Play button. Below it will be Playset None.
1. Click the combo box and select Add New Playset. (Scroll with NVDA right or NVDA numpad 6, select with nvda enter or nvda numpad enter.)
1. Enter any name and confirm. It will open Playsets menu.
1. Click Add more Mods, choose Select all, then click Add 1 to playset.
1. Return to Home, scroll down to playset and select your new playset in the combo box.
1. Then hit Play.
