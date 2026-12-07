---
icon: simple/unrealengine
---

# PAL-ing Your Mod

!!! Danger "This Section is for an empty Unreal Project only"

## :simple-wwise: Generate Soundbanks...

=== ":fontawesome-brands-windows: Windows"

    In the Wwise Browser within the Unreal Project, click `Generate Soundbanks...`

    ![](img/Generate SoundBanks.png)

    Then `Generate`

    ![](img/Generate.png)

    Once it's done, go to the "WwiseAudio" directory under "Content". From the Wwise Browser, click and drag the "Events" folder into the "WwiseAudio" folder.

    ![](img/Events Folder.png)

=== ":simple-linux: Linux"

    In Wwise, press ++shift+b++

    With the new window, click `Generate All`

    ![](img/Generate SoundBanks Linux.png)

    Once it's done, go back to Unreal Engine. Then go in the "WwiseAudio" directory under "Content". From the Wwise Browser, click and drag the "Events" folder into the "WwiseAudio" folder.

    ![](img/Events Folder.png)

!!! info
    If you already have an Events folder within the WwiseAudio directory, and this is your second time making a mod. Delete the Events folder within WwiseAudio, or move it somewhere else.


----

## :fontawesome-solid-chart-pie: Making a PAL (Primary Asset Label)

### :lucide-corner-down-right: Making a Data Asset

??? Info "If this is your first time"
    I recommend you create a folder in "Content" named: `YourUserName_PAL` and placing all of your PALs there.

    ??? Example 
        If I made this folder, I would name it: `Gamest23_PAL`

        ![](img/PALFolder.png)

Either Right-Click on an empty space, or click `+ ADD`

Then Search for `Data Asset` and create it by clicking on the result.

![](img/Data Asset Search.png)


Within the pop-up Search, type `Primary` and click `Primary Asset Label`

![](img/Primary Asset Label.png)

Name it whatever you wish, and open it by Double-Clicking on the new Asset.

The following fields need to be modified:

??? Info "Priority"
    This sets the load priority for assets. Higher the number, higher the priority.

    ??? Example
        Example: If `Mod1` had a priority of 3, and `Mod2` that replaces the same assets as `Mod1` had a priority of 4, Payday 3 will load `Mod2` assets instead of `Mod1`'s.

??? Info "Chunk ID"
    This field is to be set a number above `zero`, and to **not** conflict/share with other local PAL's Chunk ID. You don't have to worry with this conflicting with mods *outside* your project. This assigns the ID to the cooked assets and needs to be remembered later.

`Cook Rule` Needs to be set to `Always Cook`

`Is Runtime Label` Needs to be `Enabled`

`Include Redirectors` is not necessary to be `Enabled` or `Disabled` for the functionality of your mod.

### :lucide-corner-down-right: Explicit Assets

This is where your Wwise Events go.

In the Content Browser, go to the "WwiseAudio" folder and open the "Events" folder.

Either go folder by folder and find the Events :Wwise-event:. Or in the `Search Content` field, type "Event" and click `AK Audio Event`.

Select the Events :Wwise-event:. Either by clicking on one, then ++ctrl++ clicking the others. Or press ++ctrl+a++ to select everything.

Then, click and drag them into the `Explicit Assets` field.

![](img/Explicit Assets.png)

You can now save the PAL by either doing `Save All` and `Save Selected`.

![](img/Save All.png) ![](img/Save Selected.png)

Or by clicking on this icon:

![](img/Save Icon.png)

----

## :material-package-variant-closed: Packing Project

Click `Platforms`, then hover over `Windows`, and click `Package Project`

![](img/Package Project.png)

=== ":fontawesome-brands-windows: Windows"

    It will prompt where you would like to Package the Project. I personally made a folder on my desktop named `UE5 Output` and direct it there every time.

=== ":simple-linux: Linux"

    It will prompt where you would like to Package the Project. Direct it to the previously created `UE5Output` folder at the root of the `C:` drive.

This will prompt every time you do this, and you can have it output to the same folder every time.

!!! Info "If this is your first time doing this, this may take a while."
 

### :lucide-corner-down-right: Getting Ready for Deployment

=== ":fontawesome-brands-windows: Windows"

    Once the notification from Unreal Engine disappears, go to the folder you pointed it to previously.

=== ":simple-linux: Linux"

    Once the notification from Unreal Engine disappears, go to the folder you pointed it to previously in your file browser.

    It'll be located in your `Home folder > WinePrefixes > PD3Modding > drive_c > UE5Output`

Then go to:

`Windows > PAYDAY3 > Content > Paks`

Inside will include files that have `pakchunk#-Windows.ucas` `.utoc` and `.pak`

The files you want are the ones where the number (the # in the example above) matches the Chunk ID you put in for your PAL.

For example, if you put the Chunk ID as 1. Then the three files you want are the ones labeled `pakchunk1-Windows`

Once you found them, create a new folder. Name it to what your mod name is. Then place the three files mentioned previously, inside that new folder.

You need to re-name those 3 files. The name itself does not matter. What **does** matter, is at the end you put `_P`. Without it, your mod will not load.

Example:

* `WalkingSFX_P.pak`
* `WalkingSFX_P.utoc`
* `WalkingSFX_P.ucas`

### :lucide-corner-down-right: Media Files

Before we can add this to Payday 3, we need the media/audio files.

=== ":fontawesome-brands-windows: Windows"

    Right-Click the .pak file, and Unpack with Repak.

    ![](img/Unpack.png)

    Then delete the .pak file.

    Open the new folder, and you need to create several folders inside to match this directory:

    `PAYDAY3 > Content > WwiseAudio`

    ----

    Now, in a new file explorer instance, navigate to your Unreal Engine Project files. By default, it's located in:

    `Documents > Unreal Projects > YourProjectName`

    Within your project's files, navigate to:

    `Saved > Cooked > Windows > YourProjectName > Content > WwiseAudio`

    You're going to copy the following folders:

    `Event`

    `Events`

    `Media`

    To the WwiseAudio folder you made previously.

    ----

    Now navigate back to where you originally unpacked the .pak file.

    Select the folder that is next to your `.utoc` and `.ucas`, Right-Click and `Pack with Repak`.

    ![](img/PackwithRepak.png)

    Then delete the folder.

=== ":simple-linux: Linux"

    === ":material-arch: Arch"

        Open a new terminal in the directory, and enter this command (replacing `<.pak FILE>` with the pak file name):

        ``` { .sh .copy }
        repak unpack <.pak FILE>
        ```

        You can add the .pak directory by dragging and dropping the file onto the terminal.

        Then delete the .pak file.

        Open the new folder, and you need to create several folders inside to match this directory:

        `PAYDAY3 > Content > WwiseAudio`

        ----

        Now, in a new file browser instance, navigate to your Unreal Engine Project files. By default, it's located in:

        `Documents > Unreal Projects > YourProjectName`

        Within your project's files, navigate to:

        `Saved > Cooked > Windows > YourProjectName > Content > WwiseAudio`

        You're going to copy the following folders:

        `Event`

        `Events`

        `Media`

        To the `WwiseAudio` folder you made previously.

        ----

        Now in the same terminal, enter this (replacing `<YOUR FOLDER>` with the unpacked folder name):

        ``` { .sh .copy }
        repak pak <YOUR FOLDER>
        ```

        Then delete the folder you packed.

    === ":simple-ubuntu: :simple-fedora: Other"

        Open a new terminal in the directory, and enter this command (replacing `<.pak FILE>` with the pak file name):

        ``` { .sh .copy }
        $HOME/WinePrefixes/PD3Modding/drive_c/repak/repak unpack <.pak FILE>
        ```

        You can add the .pak directory by dragging and dropping the file onto the terminal.

        Then delete the .pak file.

        Open the new folder, and you need to create several folders inside to match this directory:

        `PAYDAY3 > Content > WwiseAudio`

        ----

        Now, in a new file browser instance, navigate to your Unreal Engine Project files. By default, it's located in:

        `Documents > Unreal Projects > YourProjectName`

        Within your project's files, navigate to:

        `Saved > Cooked > Windows > YourProjectName > Content > WwiseAudio`

        You're going to copy the following folders:

        `Event`

        `Events`

        `Media`

        To the `WwiseAudio` folder you made previously.

        ----

        Now in the same terminal, enter this (replacing `<FOLDER>` with the unpacked folder name):

        ``` { .sh .copy }
        $HOME/WinePrefixes/PD3Modding/drive_c/repak/repak pak <FOLDER>
        ```

        You can add the Folder directory by dragging and dropping the folder onto the terminal.

        Then delete the folder you packed.

### :lucide-corner-down-right: Testing

Put your mod's main folder (the folder you made, and placed files inside) to:

`PAYDAY3 (root) > PAYDAY3 > Content > Paks > ~mods`

Create the folder `~mods` if you don't have one.

??? Question "If you do not know where Payday 3 is installed on your device"

    Go to your Steam Library and Right-Click on Payday 3. Then hover over `Manage`, then click `Browse local files`

    ![](img/Browse Local Files.png)

## Finished

Then Launch Payday 3, and see if the audio you replaced works.