---
icon: simple/wine
---

# :simple-wine: Wine

## Installing Wine & WineTricks

Wine Version 11.23 (development branch) is what the guide uses.

!!! Warning "Using Wine on the Development branch means Wine is constantly being updated. This means that this guide can become irrelevant in the matter of an update."

Installing Wine will vary depending on the Linux used:

=== ":material-arch: Arch"

    By default, pacman will install the latest, development, version of wine.

    To install run this:

    ``` { .sh .copy }
    sudo pacman -S wine winetricks
    ```

    ----

=== ":simple-ubuntu: Ubuntu"

    [Go to the official page on how to install Wine](https://gitlab.winehq.org/wine/wine/-/wikis/Debian-Ubuntu)

    ----

=== ":simple-fedora: Fedora"

    By default, dnf will install the latest, development, version of wine.

    To install run this:

    ``` { .sh .copy }
    sudo dnf install wine winetricks
    ```

    ----

??? Tip
    If you're using a script, like [Remember Window Positions :simple-github:](https://github.com/rxappdev/RememberWindowPositions) for KDE Plasma, in your Blacklist add: 
    
    ```
    *.exe
    ```
    
## WinePrefix

??? Question "Why are we making a WinePrefix?"
    This is so we can have a controlled environment, and to ensure the following steps work without issue. You can just use the default "~/.wine" directory for your WinePrefix if you wish, you just need to keep it in mind when Creating Desktop Shortcuts comes up.

In your Distro's terminal, enter the following:

``` { .sh .copy }
mkdir ~/WinePrefixes
```

``` { .sh .copy }
echo $SHELL
```

Output matches which tab to use:

=== "/bin/fish"

    ``` { .sh .copy }
    set -x WINEPREFIX ~/WinePrefixes/PD3Modding
    ```

=== "/bin/bash"

    ``` { .sh .copy }
    export WINEPREFIX=~/WinePrefixes/PD3Modding
    ```

!!! Info "When setting the WinePrefix, it is tied to that specific terminal instance. Not any other/new one."

Enter the config (Install Wine Mono if prompted):

``` { .sh .copy }
winecfg
```

In the `Drives` tab, you need to make a new drive letter, `Y:`. That drive needs to point to your current user's home folder.

??? Example
    ![](img/WineYDrive.png)

Ensure you click Apply, then exit the config window.

## Winetricks

In the **same** terminal that set the WinePrefix, enter the following in **this specific order**:

``` { .sh .copy }
winetricks corefonts dxvk d3dcompiler_47 vkd3d dotnet35 dotnet35sp1 dotnet40 dotnet48 && winecfg -v win10
```

Some of the installers may fail, this is fine. Just run the command again, and it'll most likely succeed. If it doesn't, remove the dependency that is failing from the command.

??? Question "Why are we installing older versions of dotnet first?"
    Installing in this specific order will ensure that proper registry values are created, Wwise and Visual Studio 2022 :material-microsoft-visual-studio: uses these values to check if dotnet48 is installed. Whether this information is correct or not, this has been the most reliable way of ensuring applications see dotnet48.

You can close/exit this terminal now.

## winmetadata

To properly install Visual Studio 2022 :material-microsoft-visual-studio:, Wine needs some Windows :fontawesome-brands-windows: files. You do not need to install Windows 11 for this, we can grab the files we need from the [Windows 11 install .iso](https://www.microsoft.com/en-us/software-download/windows11)

Once it's downloaded, we need to extract it with 7z.

Install 7z:

=== ":material-arch: Arch"

    ``` { .sh .copy }
    sudo pacman -S p7zip
    ```

=== ":simple-ubuntu: Ubuntu"

    ``` { .sh .copy }
    sudo apt install p7zip-full
    ```

=== ":simple-fedora: Fedora"

    ``` { .sh .copy }
    sudo dnf install p7zip p7zip-plugins
    ```

To extract what we need from the .iso, enter the following (replacing the `<.iso FILE>` with the downloaded file):

``` { .sh .copy }
7z x <.iso FILE> -r "*.wim" -o$HOME/Downloads/TEMP/Wim
```

You can add the .iso directory by dragging and dropping the file onto the terminal.

Then enter:

``` { .sh .copy }
7z x $HOME/Downloads/TEMP/Wim/sources/install.wim -r "*.winmd" -o$HOME/Downloads/TEMP/Winmd
```

``` { .sh .copy }
cp -a $HOME/Downloads/TEMP/Winmd/1/Windows/System32/WinMetadata/*.winmd $HOME/WinePrefixes/PD3Modding/drive_c/windows/system32/winmetadata/
```

``` { .sh .copy }
cp -a $HOME/Downloads/TEMP/Winmd/1/Windows/SysWOW64/WinMetadata/*.winmd $HOME/WinePrefixes/PD3Modding/drive_c/windows/syswow64/winmetadata/
```

## Icons

Download the [icon pack](dwn/IconPack.zip)

And enter (replacing the `<.zip FILE>` with the downloaded file):

``` { .sh .copy }
sudo 7z x <.zip FILE> -o/usr/share/icons/PD3MIcons
```

You can add the .zip directory by dragging and dropping the file onto the terminal.

## Repak

=== ":material-arch: Arch"

    ```
    sudo pacman -S repak
    ```

=== ":simple-ubuntu: :simple-fedora: Other"

    Download the x64 Linux from the latest release.

    [repak :simple-github:](https://github.com/trumank/repak)

    Then run (replacing `<.tar.xz FILE>` with the downloaded file):

    ``` { .sh .copy }
    tar -xf <.tar.xz FILE> -C $HOME/WinePrefixes/PD3Modding/drive_c
    ```

    You can add the .tar.xz directory by dragging and dropping the file onto the terminal.

    Then rename that folder:

    ``` { .sh .copy }
    mv $HOME/WinePrefixes/PD3Modding/drive_c/repak_cli-x86_64-unknown-linux-gnu $HOME/WinePrefixes/PD3Modding/drive_c/repak
    ```

    ----

## Misc.

``` { .sh .copy }
mkdir -d $HOME/WindPrefixes/PD3Modding/drive_c/UE5Output
```

----

[:simple-wwise: Wwise](Wwise.md)