---
icon: simple/linux
---

# :Fmodel-fmodel: FModel

!!! Note "This guide is under the impression you went through the [:simple-linux: first time setup](../../First Time Setup/First Time Setup Linux/Linux.md)"

!!! Warning
    FModel does not operate 100% with Wine. 
    
    - Sometimes, FModel will refuse to open, regardless of what you change.
    - Some Wwise Events do not replay properly. Only way you can listen to them being to export the audio, and listen with your installed media player.
    - And potentially more undocumented issues.

## DotnetDesktop10

Download [DotnetDesktop10](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-10.0.15-windows-x64-installer)

Open a new terminal, and enter the WinePrefix.

??? "If you don't remember how"
    ``` { .sh .copy }
    echo $SHELL
    ```

    If the output is /bin/fish:

    ``` { .sh .copy }
    set -x WINEPREFIX ~/WinePrefixes/PD3Modding
    ```

    If the output is /bin/bash:

    ``` { .sh .copy }
    export WINEPREFIX=~/WinePrefixes/PD3Modding
    ```

Then enter (replacing `<.exe FILE>` with the downloaded file): 

``` { .sh .copy }
wine <.exe FILE>
```

You can add the .exe directory by dragging and dropping the file onto the terminal.

Go through the installer as usual. Once it's installed, you can close/exit the terminal.

## Download

Download Fmodel :Fmodel-fmodel: here: [fmodel.app](https://fmodel.app/)

Open a new terminal.

Extract the .zip with (replacing `<.zip FILE>` with the downloaded file):

``` { .sh .copy }
7z x <.zip FILE> -o$HOME/WinePrefixes/PD3Modding/drive_c/Fmodel
```

You can add the .zip directory by dragging and dropping the file onto the terminal.

## :fontawesome-solid-display: Creating a desktop shortcut

Open a new terminal, and enter (if you haven't before):

``` { .sh .copy }
mdkir -p $HOME/bin
```

Start with: 

``` { .sh .copy }
nano $HOME/bin/Fmodel.sh
```

Then paste this in:

``` { .sh .copy }
#!/usr/bin/env bash
export WINEPREFIX="$HOME/WinePrefixes/PD3Modding"
exec wine "C:\Fmodel\FModel.exe"
```

Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

Then do:

``` { .sh .copy }
chmod +x $HOME/bin/Fmodel.sh
```

To make a desktop file:

``` { .sh .copy }
nano "$HOME/Desktop/FModel.desktop"
```

And paste in:

``` { .sh .copy }
[Desktop Entry]
Name=FModel
Type=Application
Exec=$HOME/bin/Fmodel.sh
Icon=$HOME/WinePrefixes/PD3Modding/drive_c/IconPack/FModel-icon.png
StartupNotify=true
Terminal=false
```
Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

Then do:

``` { .sh .copy }
chmod +x "$HOME/Desktop/FModel.desktop"
```

## Setup

Open FModel :Fmodel-fmodel:

??? "If FModel :Fmodel-fmodel: does not open"
    Change Fmodel.sh

    ``` { .sh .copy }
    nano $HOME/bin/Fmodel.sh
    ```

    To:

    ``` { .sh .copy }
    #!/usr/bin/env bash
    export WINEPREFIX="$HOME/WinePrefixes/PD3Modding"
    exec env -u DOTNET_ROOT -u DOTNET_BUNDLE_EXTRACT_BASE_DIR wine "C:\Fmodel\FModel.exe"

    ```

    Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

With this window open, you want to click on the up and down arrows beneath "ADD UNDETECTED GAME"

![](img/DirectorySelector.png)

In the Directory field, click the 3 dots, and navigate to your Payday 3 install directory. Use/open the root folder for Payday 3, then click the blue plus button.

![](img/Directory.png)

The "Detected Game" field should now be `PAYDAY3`

The "UE Versions: should be `GAME_UE5_5`

![](img/DetectedGame.png)

??? Bug "If the dropdown menus are black/blank"

    In your WinePrefix,

    ??? "If you don't remember how to enter the WinePrefix"
        ``` { .sh .copy }
        echo $SHELL
        ```

        If the output is /bin/fish:

        ``` { .sh .copy }
        set -x WINEPREFIX ~/WinePrefixes/PD3Modding
        ```

        If the output is /bin/bash:

        ``` { .sh .copy }
        export WINEPREFIX=~/WinePrefixes/PD3Modding
        ```

    Enter:

    ``` { .sh .copy }
    wine reg add 'HKCU\Software\Microsoft\Avalon.Graphics' /v DisableHWAcceleration /t REG_DWORD /d 1 /f
    ```

    And restart FModel :Fmodel-fmodel:

And click OK

## AES

Under Directory, click AES

![](img/AES.png)

And enter the following:

`0x27DFBADBB537388ACDE27A7C5F3EBC3721AF0AE0A7602D2D7F8A16548F37D394`

![](img/AESOK.png)

And click OK.

## Mapping File

You can generate a .usmap with FModel :Fmodel-fmodel: locally.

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