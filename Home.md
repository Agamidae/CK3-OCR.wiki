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

[Autohotkey download](https://drive.google.com/file/d/14Ym7rWBlNQLbCX7c_a-f_3Wrndl1KFu0). We need it to dismiss tooltips in the game. Plus it speeds up OCR interactions.

[Autohotkey for Spanish keyboards](https://drive.google.com/file/d/1zUNTv8xjhpLL12a4-wZ_D3w6Ai0sQTh4/view?usp=sharing). Use this version if you don't have slash key near Enter. it uses dash and dot for click and right-click.

If you already use Autohotkey, you can download the scripts separately:

[Autohotkey script](https://drive.google.com/file/d/0B3vYWplGKYJAd3ZDdFhVX2dBVXc/view?usp=share_link&resourcekey=0-_Nr25ZBrm2mqXeVvKM902w)

[Spanish Autohotkey script](https://drive.google.com/file/d/1X6ZPBcNv7IQi5eOnYrlQAFTe7iEbaTF3/view?usp=sharing)

## Git

You may also clone this repository, if you're familiar with git, to Documents\Paradox Interactive\Crusader Kings III\mod and use the default CK3-OCR name for the new folder.

Then copy OCR-Support.mod to the \mod folder. It links to CK3-OCR/OCR-Support, so if you rename the folder, change the path in this file too.

This will make it easier to update the mod. The repo includes settings and Autohotkey.

<h1>If not using Steam, copy mod files</h1>
<p>
Unzip the archive and place OCR-Support folder and OCR-Support.mod to Documents\Paradox Interactive\Crusader Kings III\mod<br>
Create mod folder if it doesn't exist.<br>
Place pdx_settings.txt in the folder above it: Documents\Paradox Interactive\Crusader Kings III<br>
This will ensure good settings for the mod. When the mod updates, you won't need to copy pdx_settings again.
</p>

<h1>Enable the mod</h1>
<p>There are two methods to enable the mod and launch the game:</p>

<h2>If you downloaded manually and have access to game files</h2>
<p>Copy dlc_load.json, included in your download, to Documents\Paradox Interactive\Crusader Kings III<br>
Then launch the game using ck3.exe file in the game directory, binaries folder.</p>
This way we bypass the launcher, which otherwise can be a hassle.

<h2>Using the launcher.</h2>
<p>Launch the game from Steam, it will opens the Paradox launcher where we manage mods and DLCs.<br>
First, check if you have link Playsets between DLC and All Installed Mods.</p>
<h2>If you have Playsets in the launcher:</h2>
<ol>
<li>Select Playsets.</li>
<li>Click Add more Mods, choose Select all, then click Add 1 to playset.</li>
<li>Go back to Home, scroll down to the Play button. Below it, it should say Playset Initial Playset. If that's correct, hit Play.</li>
<li>If it says Playset None, click the combo box, and select Initial Playset. (scroll with NVDA right or NVDA numpad 6, select with nvda enter or nvda numpad enter.)</li>
<li>Then hit Play.</li>
</ol>

<h2>If you don't have Playsets, you'll need to create one:</h2>
<ol>
<li>Scroll down to Play button. Below it will be Playset None.</li>
<li>Click the combo box and select Add New Playset. (Scroll with NVDA right or NVDA numpad 6, select with nvda enter or nvda numpad enter.)</li>
<li>Enter any name and confirm. It will open Playsets menu.</li>
<li>Click Add more Mods, choose Select all, then click Add 1 to playset.</li>
<li>Return to Home, scroll down to playset and select your new playset in the combo box.</li>
<li>Then hit Play.</li>
</ol>