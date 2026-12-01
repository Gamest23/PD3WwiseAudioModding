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

    ``` { .yaml .copy }
    sudo pacman -U https://archive.archlinux.org/packages/w/wine/wine-11.0-1-x86_64.pkg.tar.zst
    ```

    If you still have wine installed, remove it:

    ``` { .yaml .copy }
    sudo pacman -Rns wine
    ```

    Then:
    
    ``` { .yaml .copy }
    sudo pacman -S winetricks
    ```
    
    To ensure that wine won't get updated, you need to edit `/etc/pacman.conf`
    
    See more on the [Official Wiki](https://wiki.archlinux.org/title/Pacman#Skip_package_from_being_upgraded)

=== ":simple-ubuntu: Ubuntu"

    [Go to the official page on how to install Wine](https://gitlab.winehq.org/wine/wine/-/wikis/Debian-Ubuntu)

=== ":simple-fedora: Fedora"

    By default, dnf will install the latest, development, version of wine.

    First install (if you haven't already) versionlock: 
    
    ``` { .yaml .copy }
    sudo dnf install 'dnf-command(versionlock)'
    ```

    To specifically install 11.0 run this:

    ``` { .yaml .copy }
    sudo dnf install wine-11.0-3.fc44
    ```

    Then (this only applies after a restart): 
    
    ``` { .yaml .copy }
    sudo dnf versionlock add wine
    ```

    Then: 
    
    ``` { .yaml .copy }
    sudo dnf install winetricks
    ```

----

## WinePrefix

??? "Why are we making a WinePrefix?"
    This is so we can have a controlled environment, and to ensure the following steps work without issue.

In your Distro's terminal, enter the following:

``` { .yaml .copy }
mkdir ~/WinePrefixes
```

``` { .yaml .copy }
echo $SHELL
```

Output matches which tab to use:

=== "/bin/fish"

    ``` { .yaml .copy }
    set -x WINEPREFIX ~/WinePrefixes/PD3Modding
    ```

=== "/bin/bash"

    ``` { .yaml .copy }
    export WINEPREFIX=~/WinePrefixes/PD3Modding
    ```

Opening winecfg, sets up the configuration of the WinePrefix. Install Wine Mono if it asks.

``` { .yaml .copy }
winecfg
```

Once the configuration opens, close it.

## Winetricks

In the **same** terminal, enter the following in **this specific order**:

``` { .yaml .copy }
winetricks dotnet35
```

``` { .yaml .copy }
winetricks dotnet35sp1
```

``` { .yaml .copy }
winetricks dotnet40
```

``` { .yaml .copy }
winetricks dotnet48
```

``` { .yaml .copy }
winetricks dxvk
```

``` { .yaml .copy }
winecfg -v win10
```

Some of the installers may fail, this is fine.

??? "Why are we installing older versions of dotnet first?"
    Installing in this specific order will ensure that proper registry values are created, Wwise and Visual Studio 2022 :material-microsoft-visual-studio: uses these values to check if dotnet48 is installed.

You can close/exit this terminal now.

## winmetadata

To properly install Visual Studio 2022 :material-microsoft-visual-studio:, Wine needs some windows files. You do not need to install Windows 11 for this, we can grab the files we need from the [Windows 11 install .iso](https://www.microsoft.com/en-us/software-download/windows11)

Once it's downloaded, we need to extract it with 7z.

Install 7z:

=== ":material-arch: Arch"

    ``` yaml
    sudo pacman -S p7zip
    ```

=== ":simple-ubuntu: Ubuntu"

    ``` yaml
    sudo apt install p7zip-full
    ```

=== ":simple-fedora: Fedora"

    ``` yaml
    sudo dnf install p7zip p7zip-plugins
    ```

Open a **new** terminal.

To extract what we need from the .iso, enter the following (replacing the `<YOUR ISO FILE>`):

``` { .yaml .copy }
7z x <YOUR ISO FILE> -r "*.wim" -o$HOME/Downloads/TEMP/Wim
```

You can add the .iso directory by dragging and dropping the file onto the terminal.

Then enter:

``` { .yaml .copy }
7z x $HOME/Downloads/TEMP/Wim/sources/install.wim -r "*.winmd" -o$HOME/Downloads/TEMP/Winmd
```

``` { .yaml .copy }
cp -a $HOME/Downloads/TEMP/Winmd/1/Windows/System32/WinMetadata/ $HOME/WinePrefixes/PD3Modding/drive_c/windows/system32/WinMetadata/
```

You can close/exit this terminal now.

----

[:material-microsoft-visual-studio: Visual Studio](Visual Studio.md)