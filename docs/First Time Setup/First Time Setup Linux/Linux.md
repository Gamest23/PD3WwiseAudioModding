---
icon: simple/linux
---

# :simple-linux: Linux

!!! Warning
    I do not recommend you use an "Immutable Linux Distro", such as Bazzite :Icons-bazzite: or SteamOS :simple-steam:. The guide does not support those types of Linux Distros.

    This guide does not support ARM/arm64 processors.

## Blank Project or PDML?

There are 2 ways making mods at the moment.

=== "Blank UE Project"
    - Doing this will not require the installation of the [Payday 3 Modloader](https://modworkshop.net/mod/59255) <span class="dark">:Icons-mws_logo_white:</span><span class="light">:Icons-mws_logo_black:</span> for end-users
    - But will mark you as a modded for online games with the mod installed
    - Uses at a minimum `98 GB`/`91.8 GiB` of storage

=== "Payday 3 Modkit"

    - Doing this **will** require the installation of the [Payday 3 Modloader](https://modworkshop.net/mod/59255) <span class="dark">:Icons-mws_logo_white:</span><span class="light">:Icons-mws_logo_black:</span> for end-users
    - But will **not** mark you as a modded for online games (as of right now)
    - Uses at a minimum `82 GB`/`77 GiB` of storage
    - Will also have the benefits of Payday Mod loader such as:
        -  In-Game Mod Manager
        -  Integrated Mod Settings
        -  And more
    - Though mods that are replacing Base Game assets, may require for the mod to be "re-forged" with a new .jmap

!!! Info
    Creating any jukebox add-on mods, will require the installation of the Modkit

If you wish to use the Modkit, then follow the [Payday 3 Modding Documentation](https://payday3-modding.github.io/Documentation/payday3-modding/index.html) instead. You can still use this website to learn how to use Wwise and how to use it for specifically Payday 3. Start at [:simple-wwise: Wwise Information](../../UsingWwise/WwiseInfo.md) once you have it setup.

If you wish to just use a blank Unreal Engine Project, then continue.

----

## Disclaimer

This entire process was tested and used on CachyOS :simple-cachyos:, an Arch :material-arch: based Linux Distro. The translation may or may not be accurate with other Distros like Ubuntu :material-ubuntu: or Fedora :material-fedora:

This process also **requires** sudo access on your linux device.

## Tools to install

[Linux-File-Converter-Addon :simple-github:](https://github.com/Lich-Corals/linux-file-converter-addon) to convert media files locally instead of relying on a website.

----

[:simple-wine: Wine](Wine.md)
