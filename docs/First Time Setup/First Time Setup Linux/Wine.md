---
icon: simple/wine
---

# :simple-wine: Wine

## Installing Wine

Version 11.0 (stable branch) is what the guide uses, as it is the most reliable.

Installing Wine will vary depending on the Linux used:

=== ":material-arch: Arch"

    By default, pacman will install the latest, development, version of wine.

    To install specifically version 11.0 run this:

    ``` { .sh .copy }
    sudo pacman -U https://archive.archlinux.org/packages/w/wine/wine-11.0-1-x86_64.pkg.tar.zst
    ```

    If you still have wine installed, remove it:

    ``` { .sh .copy }
    sudo pacman -Rns wine
    ```

    Then:
    
    ``` { .sh .copy }
    sudo pacman -S winetricks
    ```
    
    To ensure that wine won't get updated, you need to edit `/etc/pacman.conf`
    
    See more on the [Official Wiki](https://wiki.archlinux.org/title/Pacman#Skip_package_from_being_upgraded)

    ----

=== ":simple-ubuntu: Ubuntu"

    [Go to the official page on how to install Wine](https://gitlab.winehq.org/wine/wine/-/wikis/Debian-Ubuntu)

    ----

=== ":simple-fedora: Fedora"

    By default, dnf will install the latest, development, version of wine.

    First install (if you haven't already) versionlock: 
    
    ``` { .sh .copy }
    sudo dnf install 'dnf-command(versionlock)'
    ```

    To specifically install 11.0 run this:

    ``` { .sh .copy }
    sudo dnf install wine-11.0-3.fc44
    ```

    Then (this only applies after a restart): 
    
    ``` { .sh .copy }
    sudo dnf versionlock add wine
    ```

    Then: 
    
    ``` { .sh .copy }
    sudo dnf install winetricks
    ```
    
    ----


## WinePrefix

??? Question "Why are we making a WinePrefix?"
    This is so we can have a controlled environment, and to ensure the following steps work without issue.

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

Opening winecfg, sets up the configuration of the WinePrefix. Install Wine Mono if it asks.

``` { .sh .copy }
winecfg
```

Once the configuration opens, close it.

## Winetricks

In the **same** terminal that set the WinePrefix, enter the following in **this specific order**:

``` { .sh .copy }
winetricks dotnet35
```

``` { .sh .copy }
winetricks dotnet35sp1
```

``` { .sh .copy }
winetricks dotnet40
```

``` { .sh .copy }
winetricks dotnet48
```

``` { .sh .copy }
winetricks dxvk
```

``` { .sh .copy }
winecfg -v win10
```

Some of the installers may fail, this is fine.

??? Question "Why are we installing older versions of dotnet first?"
    Installing in this specific order will ensure that proper registry values are created, Wwise and Visual Studio 2022 :material-microsoft-visual-studio: uses these values to check if dotnet48 is installed.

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
cp -a $HOME/Downloads/TEMP/Winmd/1/Windows/System32/WinMetadata/ $HOME/WinePrefixes/PD3Modding/drive_c/windows/system32/WinMetadata/
```

## Icons

Download the [icon pack](dwn/IconPack.zip)

And enter (replacing the `<.zip FILE>` with the downloaded file):

``` { .sh .copy }
7z x <.zip FILE> -o$HOME/WinePrefixes/PD3Modding/drive_c/Icons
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

[:material-microsoft-visual-studio: Visual Studio](Visual Studio.md)