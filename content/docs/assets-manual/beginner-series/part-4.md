---
title: Part 4 - Placing Assets & Creating Simple Map Mods
weight: 40
---

{{% youtube id="dVBO3_ZGL_Q" %}}

## What We'll Cover in This Part

- Placing assets in CodeWalker
- Creating simple map mods
- Basic mod structure overview

## YMAP Creation

1. In the CodeWalker World View, navigate to the top-left corner, and open the project window.
2. Once open, go to **File -> New -> Ymap File**.
3. Select your new YMAP in the project, go to **Ymap** at the top and click **New Entity**. You can now transform your entity as you wish.
4. Find the entity/model name you wish to place in the YMAP, and change the **Archetype** setting for the entity.
5. Hold **Shift** and drag the 3D Gizmo to duplicate the entity.
6. Once you are happy with your YMAP, select it and click **Calculate Extents** and **Calculate All Flags**.
7. Save your YMAP file. Give it a descriptive name, as you'll add it to your FiveM map resource in the next section.
8. In the project window, go to **Tools -> Manifest Generator**.
9. Click **Generate** and save `_manifest.ymf`. This is necessary to load the models correctly.

## Creating a FiveM Map Resource

1. Set up a new folder in your resources folder, for example, `map_mod`.
2. Inside `map_mod`, create a new folder named `stream`.
3. Create a new text file and name it `fxmanifest.lua`.
4. Paste the following contents into your `fxmanifest.lua` file:

   ```lua
   fx_version 'cerulean'
   game 'gta5'
   lua54 'yes'
   this_is_a_map 'yes'
   ```

5. Move your YMAP, `_manifest.ymf` and any other game asset files into the `stream` folder so they load properly.
6. Include your new resource in your server configuration file.

{{% article-nav %}}
