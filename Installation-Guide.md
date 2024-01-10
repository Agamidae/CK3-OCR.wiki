# Downloads
You will need to download the mod and autohotkey.

## Mod links

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2848213069). Will update automatically, can only be used if you own the game on Steam.

[Google Drive download](https://drive.google.com/file/d/1sjD179jgxnDpI6sRNO84-4RAbaQ3WSoM/view?usp=sharing). Use if you own the game on Gamepass or another platform. Will need to re-download with every update.

[Download from Github](https://github.com/Agamidae/CK3-OCR/releases). To navigate quickly, press H to go to the latest release, L to its list of files. Download Source code (zip).

## Settings

To ensure NVDA works well with the game, we have a premade settings file. It's included in the drive and github download.

If using Steam, download [pdx_settings here](https://drive.google.com/file/d/12iQnGop10WnQldt74RayC6u7zDPVxllG/view?usp=sharing). 

Place pdx_settings file in Documents\Paradox Interactive\Crusader Kings III

When the mod updates, you won't need to copy pdx_settings again.

What it does:
1. resets UI scaling to 100%. By default the game might make the interface too small.
1. lowers all graphical settings to improve performance.

## Autohotkey

[Autohotkey downloads](https://github.com/Agamidae/CK3-Autohotkey/releases).

This adds more hotkeys for the game, primarily we need it to dismiss tooltips. But it also speeds up OCR interactions.

There are multiple files in the zip folder. You'll only need one.

Choose Autohotkey.exe if you have a standard English layout keyboard. Run the file while playing CK3, it will only be active in it.

If you have a Spanish-style keyboard where slash isn't near Enter, use Spanish Autohotkey instead.

If you are already using Autohotkey, feel free to use and customize the ahk scripts.

You can move the chosen file wherever is more convenient for you.

## Git

You may also clone this repository, if you're familiar with git, to Documents\Paradox Interactive\Crusader Kings III\mod and use the default CK3-OCR name for the new folder.

Then copy OCR-Support Git version.mod to the \mod folder. It links to CK3-OCR/OCR-Support, so if you rename the folder, change the path in this file too. You'll only need to copy it once.

This will make it easier to update the mod. The repo includes settings and Autohotkey.

# If not using Steam, copy mod files


Unzip the archive and place OCR-Support folder and OCR-Support.mod to Documents\Paradox Interactive\Crusader Kings III\mod

Create mod folder if it doesn't exist.

Place pdx_settings.txt in the folder above it: Documents\Paradox Interactive\Crusader Kings III

This will ensure good settings for the mod. When the mod updates, you won't need to copy .mod file or pdx_settings again, only the mod folder.

Note, there should be no cyrillic characters in the path of your Documents folder, otherwise the game won't read the mod. Currently unclear if other languages cause the same issue.

You can tell the game to use a different folder. Open Crusader Kings III\launcher\launcher-settings.json file with a notepad and change the gameDataPath line.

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

# Play the game

Remember to run Autohotkey while playing the game!

The game may take a few minutes to load, especially on your first launch. The loading screen will say the mod version and have a loading tip.

Eventually you will hear a sound when the main menu opens.

Start a new game and play through the tutorial. It is updated for the mod and will explain important basics.

Be aware that this is a complex game and takes a while to learn. You can still have fun, while learning, so don't be discouraged.

And ask any questions you have on discord, people will be happy to help:

[Accessible Crusades discord](https://discord.com/invite/86cyvpTR)

## OCR hotkeys

Press NVDA R to scan the screen with OCR.

When you hear "Result document", OCR is done.

Use arrow keys or the numpad to navigate the results. You can read all with NVDA numpad plus or NVDA down arrow.

Space or Enter can select the focused object. However, these hotkeys might bug out and stop moving the cursor.

To move the cursor manually, press NVDA divide or NVDA shift m.

To click, Divide or NVDA left square bracket.

Then exit OCR results with Escape and scan again.

This can be sped up with Autohotkey.

Pressing slash moves the mouse, clicks, exits results and scans again, all in one key.

In addition it moves the cursor away to avoid tooltips.

You will learn Autohotkey keys in the game.