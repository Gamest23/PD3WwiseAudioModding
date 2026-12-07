---
icon: material/microsoft-visual-studio
---

# :material-microsoft-visual-studio: Visual Studio 2022

Download the installer [here :material-microsoft-visual-studio:](https://c2rsetup.officeapps.live.com/c2r/downloadVS.aspx?sku=community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030:084c1b134b364f3f90596b7f7010f501)

In a terminal, set the WinePrefix.

??? Info "If you don't remember how"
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

In your Distro's terminal, enter the following (replacing the `<.exe FILE>` with the downloaded file):

``` { .sh .copy }
wine <.exe FILE>
```

You can add the .exe directory by dragging and dropping the file onto the terminal.

Go through the initial steps until you reach a screen like this:

![VisualStudio1](img/VisualStudio1.png)

Find “Desktop development with C++” and click on it, make sure you have the following checked on the right (it may already be checked by default)

![VisualStudio2](img/VisualStudio2.png)

Then go into the Individual Components tab at the top, and search for “4.8”. Then check off the “.NET Framework 4.8 SDK”

![VisualStudio3](img/VisualStudio3.png)

Then click Install on the bottom right. This install will take a while.

Once completed, you can close the installer.

----

[:simple-unrealengine: Unreal Engine](Unreal Engine.md)