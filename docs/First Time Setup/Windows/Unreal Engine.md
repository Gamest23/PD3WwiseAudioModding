---
icon: simple/unrealengine
---

# :simple-unrealengine: Unreal Engine

## :simple-epicgames: Epic Games

With the new Epic Games launcher coming soon, you have 2 paths to choose currently:

===  ":simple-epicgames: Stable"

    We need a specific version of Unreal Engine. To install Unreal Engine, we need the [Epic Games Launcher :simple-epicgames:](https://store.epicgames.com/en-US/download) (don’t worry, it won't add Fortnite to your account). Yes, you do need to make an account if you already don’t have one.

    While you’re in the Epic Games Launcher, go ahead and claim the free game of the week on the Store tab of the app. You can do this every week, and it is a different game, just a gamer tip.

    !!! Tip
        Optionally, if you don't want to use the Epic Games launcher as an actual game library, you can hide the store and library under settings.
        
        ![](img/HideLibrary.png)

        Not shocking at all, it also makes it run faster.

    On the top left of the Epic Games Launcher, there will be 3 options. We want to select Unreal Engine.

    ![epicgames1](img/epicgames1.png)

    Then at the top, there will be different tabs. Go ahead and click the “Library” option.

    ![epicgames2](img/epicgames2.png)

    Near where you just clicked, there should be the option to install a new version of UE, click the plus sign and a new UE instance should appear grayed out.

    ![epicgames3](img/epicgames3.png)
    ![epicgames4](img/epicgames4.png)

    We do not want the latest version of UE, as Payday 3 uses version 5.5.4 as of Update 3.8

    To change the version to install, click the version number and a small menu will appear with all the options. Just find 5.5.4 and click on it.

    Then click install. A menu might pop up and say where you want to install this, just let it use the default location and click Install.

    This might take a while, depending on your internet speed. You can check your install speed with the “Downloads” option in the lower left corner.

    ![epicgames5](img/epicgames5.png)

=== ":Icons-epicpreview: Preview"

    We need a specific version of Unreal Engine. To install Unreal Engine, we need the [Epic Games Launcher :simple-epicgames:](https://launcher.epicgames.com/) (don’t worry, it won't add Fortnite to your account). Yes, you do need to make an account if you already don’t have one.

    While you’re in the Epic Games Launcher, go ahead and claim the free game of the week on the Store tab of the app. You can do this every week, and it is a different game, just a gamer tip.

    From the top, click on `</> Develop`

    ![](img/develop.png)

    Then find :simple-unrealengine: Unreal Engine, and click on the :material-cog-outline: next to `Install Unreal Engine`

    ![](img/epiccog.png)

    Click the dropdown menu for "Choose version", and change it from the latest version to `5.5.4`

    ![](img/epicchangever.png)

    Then click `Install`

    This might take a while, depending on your internet speed. You can check your install speed with the `Downloading` button on the bottom.

    ![](img/epicdownloading.png)

----

## :simple-unrealengine: Creating Empty Project

Once installed, open Unreal Engine (aka the Unreal Editor).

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

## :simple-wwise: Wwise Integration

### :lucide-corner-down-right: C++ Class

Navigate to `Tools` from the top, and click `New C++ Class`

![](img/CClass.png)

By default, it'll select "None", that's fine.

Click Next>

You can name it whatever you want, then click `Create Class`

![](img/CreateClass.png)

Once this appears, you click `OK`

![](img/RestartUE.png)

When this appears, click `No`

![](img/NoCode.png)

And now Close Unreal Engine.

### :lucide-corner-down-right: Integration

Open the Wwise Launcher you previously installed, and navigate to Unreal Engine on the left side

![](img/wwise4.png)

Click on `Integrate Wwise in Project...` next to the PAYDAY3 project.

Make sure the Integration Version is the one you previously installed:

![](img/IntegrateVersion.png)

And under Wwise Project, make sure it points to the previously downloaded project.

Then click Integrate.

Once it's completed, go to your Unreal Engine project in file explorer. By default it's located in `Documents/Unreal Projects`

### :lucide-corner-down-right: Visual Studio Files

Where the Unreal Engine Project file is, there should be a similarly named .sln next to it.

![](img/slnlocated.png)

If you don't see one, right click on the Unreal Engine Project file and click on `Generate Visual Studio project files`

Open the .sln file by double clicking it, it might prompt what app to use to open the file. Use Microsoft Visual Studio 2022.

Once open, it may give you a temporary guide, just skim through it and you're not required to login.

At the top, you want to click `Build` then `Build Solution` (or press ++ctrl+shift+b++)

![](img/BuildSolution.png)

Wait for it to build, you will know if it completed with the purple line turning gray at the bottom.

Once completed, close Visual Studio and re-open your project.

### :lucide-corner-down-right: Project Settings...

Go into Edit > Project Settings

![](img/ProjectSettings.png)

Scroll all the way to the bottom, and click on `Integration Settings`

Change the "Root Output Path" with the 3 dots, to the GeneratedSoundBanks folder located in the root of your Wwise Project.

Close Project Settings, and you should see the Wwise Browser on the right hand side.

![](img/WwiseBrowser.png)

If you don't see this, go to Window > Wwise Browser

![](img/openwwisebrowser.png)

## Finished

That is all for the setup! You are now free to explore from the top tabs to get general guiding on how to use Wwise.