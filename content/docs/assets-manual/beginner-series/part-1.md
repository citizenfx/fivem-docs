---
title: Part 1 - Tooling & Workspace Setup
weight: 10
---

{{% youtube id="GgZ82sue3kM" %}}

## What We'll Cover in This Part

- Downloading and installing CodeWalker
- Configuring CodeWalker for editing, including enabling Edit Mode
- Setting up nametables for proper asset loading
- Creating a custom RPF archive for future mods
- Installing Blender for 3D modeling
- Installing and configuring the Sollumz extension for GTAV asset creation

## Downloading CodeWalker

1. Join the **[CodeWalker Discord](https://discord.gg/codewalker)**.
2. Locate the **#releases** channel and download the latest version of CodeWalker.\
   For this series, we're using version **Dev48**.
3. In the **#tips-documentation** channel, scroll up until you find the message for **updated nametables**.
4. Download the linked `nametables.rpf` file.

## Setting Up CodeWalker

1. Extract the downloaded ZIP folder.
2. Open the folder and launch **CodeWalker RPF Explorer.exe**.\
   ![CodeWalker RPF Explorer](/assets-manual/codewalker_rpf_explorer.png)
3. On first launch, it may prompt you to set the directory for your GTAV installation.\
   ![CodeWalker GTAV Directory](/assets-manual/codewalker_select_gtav_folder_1.png)
   ![CodeWalker GTAV Directory](/assets-manual/codewalker_select_gtav_folder_2.png)
4. Go to **Options** and click **Start in Edit Mode**.\
   ![CodeWalker Edit Mode](/assets-manual/codewalker_edit_mode.png)
5. Optional: Change to **Dark Mode** via **View -> Theme -> Dark**.

## Creating a New RPF Archive

1. In CodeWalker RPF Explorer, open your GTAV root directory, right-click and select **New -> RPF Archive**.\
   You can name this archive whatever you like - it will be used in future tutorials.
2. Place the previously downloaded `nametables.rpf` file in the **root** of your GTAV folder.
3. Make sure you are in **Edit Mode**, then drag and drop `nametables.rpf` into your GTAV folder inside the **RPF Explorer**.

## Installing Blender

1. Go to [**blender.org/download**](https://www.blender.org/download/) and download the latest version.\
   For this series, we're using version **4.5.4 LTS**.
2. Once installed, open **Blender**.

## Installing the Sollumz Extension

We'll now install the **Sollumz** extension (used for GTAV asset creation).

1. Go to the official Sollumz [**GitHub Repository**](https://github.com/Sollumz/Sollumz/).
2. Select the **Releases** tab on the right, scroll down and download `Sollumz.zip`.\
   ![Sollumz GitHub Releases](/assets-manual/sollumz_github_releases.png)
   ![Sollumz GitHub Download](/assets-manual/sollumz_github_download.png)
3. Inside Blender, go to **Edit -> Preferences -> Get Extensions**.\
   ![Blender Get Extensions](/assets-manual/blender_get_extensions.png)
4. Top right, select the dropdown arrow and choose **Install from Disk**.\
   ![Blender Install from Disk](/assets-manual/blender_install_from_disk.png)
5. Select the `Sollumz.zip` file.
6. An additional window opens prompting you to install the pyMateria library, which allows for direct binary import and export.
7. To install the library, click **Install**, otherwise click **Cancel**. It is recommended to install it.

## Summary

You have now set up the basic tools required to start your GTAV 3D modding journey:

- CodeWalker
- Nametables
- Blender
- Sollumz Extension

{{% article-nav %}}
