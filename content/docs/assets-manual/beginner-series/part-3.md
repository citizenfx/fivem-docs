---
title: Part 3 - Creating GTAV Assets in Blender
weight: 30
---

{{% youtube id="FOBlazpGIhA" %}}

## What We'll Cover in This Part

- Creating new assets with Sollumz
- Adding materials
- Adding vertex colors
- Proper UV Map naming
- Creating a YTYP file
- Exporting assets back to CodeWalker

## Requirements

Before starting, ensure you have:

- A mesh of any kind
- Textures compressed in the `.dds` format

NVTT (Nvidia Texture Tools) is a great tool to create `.dds` textures.

Depending on which texture maps you have, you'll be using different shaders.
In this example, we have a **Diffuse**, **Normal** and **Specular** texture, so we will be using the `normal_spec` shader.

## Applying Your Textures

1. In the **Sollumz Tools** panel, go to **Drawables -> Shader Tools**, then press **Ctrl + F** in the list to find the `normal_spec` shader.
2. Select it and click **Create Shader Material** with the object selected.
3. Go to the **Material** tab, find the **Sollumz** tab and expand the **Texture Parameters** tab.
4. Apply each of your textures to each **Sampler** option.
5. Enable **Embedded** for each texture if you do not wish to create a texture dictionary.

## UV Maps and Vertex Colors

1. Go to the **Data properties** tab, and open the **Color Attribute** tab.
2. Remove the existing attribute, and click **+** to create a new attribute.
3. Set the name to **Color 1**, the domain to **Face Corner**, and the Data Type to **Byte Color**.
4. Depending on whether this asset is for an interior or exterior project, set the color to **red** for exterior and **green** for interior.
5. Go to the **UV Maps** tab, and ensure the UV Map is named `UVMap 0`. Sollumz will warn you if there are any issues.

## Creating Your Drawable

1. Select your mesh object.
2. In the viewport press **V**, and select **Convert to Drawable**.
3. Press **V** again and select **Export RAGE Assets**.
4. Change the export options to **Native** and **Gen8**.

## YTYP Creation

1. In the **Sollumz Tools** panel, click **Archetype Definition**.
2. Click **+** to create a new YTYP and rename the created YTYP.
3. Select your Drawable and click **Auto-Create From Selected**.
4. Click **Export YTYP**.

## Importing Files to CodeWalker

1. Drag all exported files into the RPF you created earlier.
2. Once imported, restart CodeWalker.
3. You can now view the Drawable. All textures should be applied correctly.

{{% article-nav %}}
