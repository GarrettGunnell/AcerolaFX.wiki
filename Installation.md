## Install GShade

GShade is a fork of ReShade made specifically for Final Fantasy XIV which you need to download [here](https://gposers.com/gshade/). Default ReShade will not work!

After installing you will have new folders in your Final Fantasy XIV game files:

For Steam the file path is: `C:\Program Files (x86)\Steam\steamapps\common\FINAL FANTASY XIV Online\game`

The new folders are `gshade-presets` and `gshade-shaders`.

![files1](https://user-images.githubusercontent.com/32238555/175760967-fd2baf97-05e3-480f-949f-51a68f498670.png)

### Disclaimer!

GShade optionally installs a whole lot of other shader files and presets, these other presets will destroy your memory use! These other presets allocate lots of memory for textures you won't be using, which can lead to terrible performance due to the limited memory of most GPUs. Make sure you delete all the other shaders and presets after installing the AcerolaFX shaders if this is of concern to you.

## Download AcerolaFX

Now you need to download the AcerolaFX shaders and presets [here](https://github.com/GarrettGunnell/AcerolaFX/releases/tag/v1.0.1) at the bottom of the page.

Extract the contents to get two folders `Presets` and `Shaders`. 

The contents of the `Shaders` folder need to go inside the `Shaders` folder underneath `gshade-shaders` in your Final Fantasy XIV game files, as demonstrated below.

![files2](https://i.imgur.com/4BdQKdC.png)

Additionally, delete all other folders in the `gshade-shaders` folder except `Shaders` to avoid compilation errors on startup.

The contents of the `Presets` folder need to go inside the `gshade-presets` folder in your Final Fantasy XIV game files.

![files3](https://user-images.githubusercontent.com/32238555/175761144-041d49fb-fe81-4944-b74c-788d29601d0d.png)

Next, start the game! You should see a GShade overlay telling you to press Shift+F2 to bring up the GShade overlay. Skip or do the tutorial, and then open up the preset dropdown menu to select the AcerolaFX preset you would like to use.

![gshade overlay](https://user-images.githubusercontent.com/32238555/175761346-f0b48556-eb1c-4e85-a690-5bf6dac5e011.png)

Once you select a preset, the visuals of the game should be much better (or not if you think my shaders look bad I guess). If the visuals did not change, there was probably a compilation error from following the instructions wrong. Check out the Log tab to see the error and fix it.

## Adjust Graphics Settings

Final Fantasy XIV's graphics settings can interfere with the appearance of AcerolaFX shaders. Make sure you go into the game's `System Configuration` and underneath `Display Settings` set `Full Screen Mode Gamma Correction` to `0` and adjust `Character Lighting` to personal preference. Lastly, go into `Graphics Settings` and disable `Screen Space Ambient Occlusion` so that it doesn't clash with the the `XeGTAO` AcerolaFX shader.

You're all set to play Final Fantasy XIV with AcerolaFX presets! If you'd like to learn the specifics of each shader effect for gposing, be sure to read the [user guide](https://github.com/GarrettGunnell/AcerolaFX/wiki/User-Guide)!