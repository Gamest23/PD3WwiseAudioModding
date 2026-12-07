---
icon: simple/wwise
---

# :simple-wwise: Wwise

??? Info "Do not install Visual Studio 2022 :material-microsoft-visual-studio: before Wwise"
    For some strange reason, when installing Visual Studio 2022 :material-microsoft-visual-studio: before Wwise, will blind the installer of dotnet48.

## Extracting the .exe

Go ahead and download the [AudioKinetic Launcher :Icons-audiokinetic:](https://www.audiokinetic.com/en/download/). Yes, you do have to make an account with them to install and “activate” the launcher. (make sure to remember your login information, since you need it later)

In your Distro's terminal, enter the following (replacing `<.exe FILE>` with the downloaded executable):

``` { .sh .copy }
7z x <.exe FILE> -o$HOME/Downloads/TEMP/exe
```

You can add the .exe directory by dragging and dropping the file onto the terminal.

Close/exit that terminal.

??? Question "If you're curious why we need to extract the installer instead of just running it through Wine"
    When attempting to use the installer like standard, it will be convinced the "Audiokinetic Launcher" is still currently running. Despite it not at all.

In your file browser, navigate to "Downloads/TEMP/exe/$PLUGINSDIR"

Open the directory in the terminal, you can right click on an empty space inside the folder and do so.

Then enter:

``` { .sh .copy }
7z x app-64.7z -o$HOME/WinePrefixes/PD3Modding/drive_c/Audiokinetic
```

And delete that TEMP folder:

``` { .sh .copy }
rm -rf $HOME/Downloads/TEMP
```

Close/exit that terminal.

## Logging in

In your Distro's terminal, set the WinePrefix.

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

Launch Wwise Launcher with the following command:

``` { .sh .copy }
wine 'C:\Audiokinetic\Wwise Launcher.exe'
```

Once opened, top right there's a "Sign in" button. Clicking on it should open your default web browser.

Sign in as usual.

When you meet the page that says: "Welcome Back!" **do not close it**

![](img/WelcomeBack.png)

This will not log you in, you need to grab the URL that Audiokinetic Launcher is waiting for.

To do this, Press ++f12++ on the website.

With Firefox, go to the `Console` tab. There should be a "Prevented navigation to" error with a URL.

![](img/WwiseURL.png)

The process may be similar with Chromium :simple-googlechrome: based browsers.

----

In a new terminal, set the WinePrefix.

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

Then enter (replacing `<YOUR URL>` from the previous steps, not including the ""):

``` { .sh .copy }
wine 'C:\Audiokinetic\Wwise Launcher.exe' <YOUR URL>
```

Once entered, close that terminal.

----

You should now be logged in. If you weren't, go through the process again.

You can close the ++f12++ menu by pressing ++f12++ again, you can also close the web browser now.

## Installing Wwise

On the left side, there is a Wwise tab, click it

![wwise1](img/wwise1.png)

At the bottom where it says to Install A New Version, change `Latest` to `All`

Then under Major, select version `2023.1`

Then under Version, select version `2023.1.15.8789`

![wwise2](img/wwise2.png)

Then click `Install`

In the new menu, you want to make sure the following has a blue check mark:

Authoring

SDK (C++)

Windows

![wwise3](img/wwise3.png)

Then click Next. Ignore the next screen and click Install. And accept.

The installer will fail, this is fine, the solution? Literally keep clicking `Retry` and it'll eventually work.

Once it installs, close Audiokinetic Launcher and close the terminal.

## Wwise Project

In your Distro's terminal, download this epic [PD3WwiseProject](https://github.com/Gamest23/PD3WwiseProject/archive/refs/heads/main.zip) [:simple-github:](https://github.com/Gamest23/PD3WwiseProject) that is totally done right now:

``` { .sh .copy }
git -C $HOME/WinePrefixes/PD3Modding/drive_c clone https://github.com/Gamest23/PD3WwiseProject
```

## :fontawesome-solid-display: Create desktop shortcuts

In your Distro's terminal, enter:

``` { .sh .copy }
mdkir -p $HOME/bin
```

You are going to make two shortcuts.


### :lucide-corner-down-right: Wwise/Audiokinetic Launcher

Start with: 

``` { .sh .copy }
nano $HOME/bin/WwiseLauncher.sh
```

Then paste this in:

``` { .sh .copy }
#!/usr/bin/env bash
export WINEPREFIX="$HOME/WinePrefixes/PD3Modding"
exec wine "C:\Audiokinetic\Wwise Launcher.exe"
```

Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

Then do:

``` { .sh .copy }
chmod +x $HOME/bin/WwiseLauncher.sh
```

To make a desktop file:

``` { .sh .copy }
nano "$HOME/Desktop/Wwise Launcher.desktop"
```

And paste in:

``` { .sh .copy }
[Desktop Entry]
Name=Wwise Project
Type=Application
Exec=$HOME/bin/WwiseLauncher.sh
Icon=$HOME/WinePrefixes/PD3Modding/drive_c/Icons/AudiokineticLauncher.png
StartupNotify=true
Terminal=false
```
Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

Then do:

``` { .sh .copy }
chmod +x "$HOME/Desktop/Wwise Launcher.desktop"
```

### :lucide-corner-down-right: Wwise Project Launcher

Then to make another:

``` { .sh .copy }
nano $HOME/bin/WwiseProject.sh
```

Then paste this in:

``` { .sh .copy }
#!/usr/bin/env bash
export WINEPREFIX="$HOME/WinePrefixes/PD3Modding"
exec wine "C:\Audiokinetic\Wwise2023.1.15.8789\Authoring\x64\Release\bin\Wwise.exe" "C:\PD3WwiseProject\PAYDAY3.wproj"
```

Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

Then do:

``` { .sh .copy }
chmod +x $HOME/bin/WwiseProject.sh
```

To make a desktop file:

``` { .sh .copy }
nano "$HOME/Desktop/Wwise PAYDAY3 Project.desktop"
```

And paste in:

``` { .sh .copy }
[Desktop Entry]
Name=Wwise PAYDAY3 Project
Type=Application
Exec=$HOME/bin/WwiseProject.sh
Icon=$HOME/WinePrefixes/PD3Modding/drive_c/Icons/Wwise-icon.png
StartupNotify=true
Terminal=false
```
Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

Then do:

``` { .sh .copy }
chmod +x "$HOME/Desktop/Wwise PAYDAY3 Project.desktop"
```

----

[:material-microsoft-visual-studio: Visual Studio](Visual Studio.md)