---
icon: simple/unrealengine
---

# :simple-unrealengine: Unreal Engine

## :simple-epicgames: Epic Games launcher

Yes, we do need to install the Windows version of Epic Games. The "native" Epic Games launcher does not give the option to install the Windows version of Unreal Engine.

===  ":simple-epicgames: Stable"

    Since Epic Games made it really difficult to get the Windows installer on Linux, [Click Here](http://launcher-public-service-prod06.ol.epicgames.com/launcher/api/installer/download/EpicGamesLauncherInstaller.exe) to download it instead.

    Open a new terminal, and enter the WinePrefix previously created.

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

    Then enter (replacing `<.exe FILE>` with the downloaded executable): 

    ``` { .sh .copy }
    wine <.exe FILE>
    ```

    You can add the .exe directory by dragging and dropping the file onto the terminal.

    Go through and log in like usual.

    Once you're logged in, I recommend that you disable:

    - Minimize to System Tray
    - Run When My Computer Starts
    - Game Library
    - Notifications

    ??? Example "Example image"
        ![](img/EpicSettings.png)

    If it gives you a notification of "We are having trouble reconnecting you to Epic Games. Please check your internet connection." ignore it.

=== ":Icons-epicpreview: Preview"

    !!! Bug "The new (preview) version of the Epic Games launcher does not work with Wine currently"

    Since Epic Games made it really difficult to get the Windows installer on Linux, [Click Here](https://launcher-public-service-prod06.ol.epicgames.com/launcher/api/installer/download/EpicGamesLauncherSetup-x86_64.exe) to download it instead.

## :simple-unrealengine: Installing Unreal Engine

===  ":simple-epicgames: Stable"

    On the top left of the Epic Games Launcher, there will be 2 options. We want to select Unreal Engine.

    ![epicgames1](img/epicgames1.png)

    Then at the top, there will be different tabs. Go ahead and click the “Library” option.

    ![epicgames2](img/epicgames2.png)

    Near where you just clicked, there should be the option to install a new version of UE, click the plus sign and a new UE instance should appear grayed out.

    ![epicgames3](img/epicgames3.png)
    ![epicgames4](img/epicgames4.png)

    We do not want the latest version of UE, as Payday 3 uses version 5.5.4 as of Update 3.8

    To change the version to install, click the version number and a small menu will appear with all the options. Just find 5.5.4 and click on it.

    Then click install. A menu might pop up and say where you want to install this, just let it use the default location and click Install.

    This will take a while, regardless of your internet speed. You can check your install speed with the “Downloads” option in the lower left corner.

    ![epicgames5](img/epicgames5.png)

=== ":Icons-epicpreview: Preview"

    !!! Bug "The new (preview) version of the Epic Games launcher does not work with Wine currently"

## :simple-unrealengine: Unreal Engine Project

In the Epic Games launcher, open Unreal Engine (aka the Unreal Editor).

First time opening it may take a while.

You are going to create a new project, name your project `PAYDAY3` and ensure you don't have any starter content.

![](img/CreatProj.png)

Once you create the project, it will load the project itself. This may take a while depending on your CPU speed, this will only happen on the first launch.

### :lucide-corner-down-right: Reduce Computer Resource Usage

Clicking on the 3 lines here:

![](img/Realtime.png)

I recommend you disable `Realtime`

Then click on `Lit` and change it to `Unlit`

![](img/Unlit.png)

### :lucide-corner-down-right: Project Settings

Go to Edit > Project Settings

![](img/ProjectSettings.png)

In the Search Bar, type in `Generate Chunks`

And enable `Generate Chunks`

![](img/GenerateChunks.png)

### :lucide-corner-down-right: Shipping Toggle

Click `Platforms` near the top.

Hover over Windows and enable `Shipping`

![](img/Platforms.png)

Close Unreal Engine, and Epic Games.

## :fontawesome-solid-display: Creating Desktop Shortcuts

In your Distro's terminal, enter (if you haven't already):

``` { .sh .copy }
mdkir -p $HOME/bin
```

You are going to make two shortcuts.

### :lucide-corner-down-right: Unreal Editor

===  ":simple-epicgames: Stable"

    Start with:

    ``` { .sh .copy }
    nano $HOME/bin/UnrealEditor.sh
    ```

    Then paste this in:

    ``` { .sh .copy }
    #!/usr/bin/env bash
    export WINEPREFIX="$HOME/WinePrefixes/PD3Modding"
    exec wine "C:\Program Files\Epic Games\UE_5.5\Engine\Binaries\Win64\UnrealEditor.exe"
    ```

    Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

    Then do:

    ``` { .sh .copy }
    chmod +x $HOME/bin/UnrealEditor.sh
    ```

    To make a desktop file:

    ``` { .sh .copy }
    nano "$HOME/Desktop/Unreal Editor.desktop"
    ```

    And paste in:

    ``` { .sh .copy }
    [Desktop Entry]
    Name=Unreal Editor
    Type=Application
    Exec=$HOME/bin/UnrealEditor.sh
    Icon=$HOME/WinePrefixes/PD3Modding/drive_c/Icons/UE.png
    StartupNotify=true
    Terminal=false
    ```
    Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

    Then do:

    ``` { .sh .copy }
    chmod +x "$HOME/Desktop/Unreal Editor.desktop"
    ```

=== ":Icons-epicpreview: Preview"

    !!! Bug "The new (preview) version of the Epic Games launcher does not work with Wine currently"

### :lucide-corner-down-right: Unreal Engine Project

===  ":simple-epicgames: Stable"

    Start with: 

    ``` { .sh .copy }
    nano $HOME/bin/UnrealProject.sh
    ```

    Then paste this in:

    ``` { .sh .copy }
    #!/usr/bin/env bash
    export WINEPREFIX="$HOME/WinePrefixes/PD3Modding"
    exec wine "C:\Program Files\Epic Games\UE_5.5\Engine\Binaries\Win64\UnrealEditor.exe" "$HOME/Documents/Unreal Projects/PAYDAY3/PAYDAY3.uproject"
    ```

    Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

    Then do:

    ``` { .sh .copy }
    chmod +x $HOME/bin/UnrealProject.sh
    ```

    To make a desktop file:

    ``` { .sh .copy }
    nano "$HOME/Desktop/Unreal PAYDAY3 Project.desktop"
    ```

    And paste in:

    ``` { .sh .copy }
    [Desktop Entry]
    Name=Unreal PAYDAY3 Project
    Type=Application
    Exec=$HOME/bin/UnrealProject.sh
    Icon=$HOME/WinePrefixes/PD3Modding/drive_c/Icons/UEPJ.png
    StartupNotify=true
    Terminal=false
    ```
    Press ++ctrl+x++ to start exit, ++y++ to save, then ++enter++ to finalize.

    Then do:

    ``` { .sh .copy }
    chmod +x "$HOME/Desktop/Unreal PAYDAY3 Project.desktop"
    ```

=== ":Icons-epicpreview: Preview"

    !!! Bug "The new (preview) version of the Epic Games launcher does not work with Wine currently"

## Wwise Integration

Open the Unreal Engine Project with the shortcut you created.

Navigate to `Tools` from the top, and click `New C++ Class`

![](img/CClass.png)

By default, it'll select "None", that's fine.

Click Next>

You can name it whatever you want, then click `Create Class`

![](img/CreateClass.png)

Once this appears, you click OK

![](img/RestartUE.png)

When this appears, click No

![](img/NoCode.png)

And now Close Unreal Engine.

Open the Wwise Launcher via the shortcut you previously created, and navigate to Unreal Engine on the left side

![](img/wwise4.png)

Click on `Integrate Wwise in Project...` next to the PAYDAY3 project.

Make sure the Integration Version is the one you previously installed:

![](img/IntegrateVersion.png)

And under Wwise Project, make sure it points to the previously downloaded project.

Then click Integrate.

Once it's completed, close Wwise/Audiokinetic Launcher. Re-open the Unreal Engine Project.

It should prompt you to REBUILD something, accept. This may take a while, depending on your CPU speed.

Once it's done, and opened Unreal Engine:

Go into Edit > Project Settings

![](img/ProjectSettings.png)

Scroll all the way to the bottom, and click on `Integration Settings`

Change the "Root Output Path" with the 3 dots, to the GeneratedSoundBanks folder located in the root of your Wwise Project.

Close Project Settings, and you should see the Wwise Browser on the right hand side.

![](img/WwiseBrowser.png)

If you don't see this, go to Window > Wwise Browser

![](img/openwwisebrowser.png)

And drag that browser tab next to "Outliner".

## Finished

That is all for the setup! You are now free to explore from the top tabs to get general guiding on how to use Wwise.