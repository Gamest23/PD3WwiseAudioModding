---
icon: fontawesome/brands/windows
---

# :Fmodel-fmodel: FModel

## Download

Download Fmodel here: [fmodel.app](https://fmodel.app/)

Extract the .exe file from the .zip file into a dedicated folder, located somewhere like your desktop.

## Setup

Open `FModel.exe`

With this window open, you want to click on the up and down arrows beneath "ADD UNDETECTED GAME"

![](img/DirectorySelector.png)

In the Directory field, click the 3 dots, and navigate to your Payday 3 install directory. Use/open the root folder for Payday 3, then click the blue plus button.

![](img/Directory.png)

The "Detected Game" field should now be `PAYDAY3`

The "UE Versions: should be `GAME_UE5_5`

![](img/DetectedGame.png)

And click OK

## AES

Under Directory, click AES

![](img/AES.png)

And enter the following:

`0x27DFBADBB537388ACDE27A7C5F3EBC3721AF0AE0A7602D2D7F8A16548F37D394`

![](img/AESOK.png)

And click OK.

## Mapping File

You can generate a .usmap with FModel locally.

Click Settings at the top

![](img/Settings.png)

Enable and generate the Mapping file with the appropriate button.

![](img/GenerateMapping.png)

!!! Warning
    You need to generate a new Mapping file every time Payday 3 updates.

## Our use case

Having the "Loading Mode" set to All, then clicking `Load` pulls up a list of Payday 3's assets.

Go to `PAYDAY3 > Content > WwiseAudio > Events`

This is the folder of assets we replace to make Wwise Event audio mods.

Opening any of the assets in here will just play the audio tied to them, not 100% useful.