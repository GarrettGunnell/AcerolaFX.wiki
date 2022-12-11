## Install GShade

GShade is a fork of ReShade made specifically for Final Fantasy XIV which you need to download [here](https://gposers.com/gshade/). **Default ReShade will not work!** (unless you know what you're doing)

After installing you will have new folders in your Final Fantasy XIV game files and User files.

### Disclaimer!

GShade optionally installs a whole lot of other shader files and presets. These other shaders allocate lots of memory for textures you won't be using, which can lead to terrible performance due to the limited memory of most GPUs. If this is of concern to you make sure to check the `Do Not Load Unused Shaders` box in the `Settings` tab to conserve resources.

## Download AcerolaFX

Now you need to download the AcerolaFX shaders, presets and textures [here](https://github.com/GarrettGunnell/AcerolaFX/releases) of the latest release.

Extract the contents to get three folders `Presets`, `Shaders` and `Textures`. 

The first folder you need to care about is `C:\Users\Public\GShade Custom Shaders\Shaders`

Here you want to copy all of the shaders inside the AcerolaFX shaders folder (as well as the `Includes` folder) into the `GShade Custom Shaders` `Shaders` folder like so:



![shaderfilepath](https://user-images.githubusercontent.com/32238555/206882990-4b533b9c-8b00-49ce-b2c5-590930eed33a.png)


The next folder you need to care about is in your Final Fantasy XIV game files. For steam, this file path is `C:\Program Files (x86)\Steam\steamapps\common\FINAL FANTASY XIV Online\game`.

Here you will find a folder called `gshade-presets`.

The contents of the AcerolaFX `Presets` folder need to go inside the `gshade-presets` folder in your Final Fantasy XIV game files, like so (there's probably a lot more folders in this file for you but I deleted them):

![files3](https://user-images.githubusercontent.com/32238555/175761144-041d49fb-fe81-4944-b74c-788d29601d0d.png)

The last folder you need to care about is at the file path `C:\Users\Public\GShade Custom Shaders\Textures`. Here you want to put all the contents of the `Textures` folder that came with the AcerolaFX download. Like so:

![textures](https://user-images.githubusercontent.com/32238555/204273145-4bcf9b3b-ff15-4e2c-9380-f4d5decbb6f2.png)


Next, start the game! You should see a GShade overlay telling you to press Shift+F2 to bring up the GShade overlay. Skip or do the tutorial, and then open up the preset dropdown menu to select the AcerolaFX preset you would like to use.

![gshade overlay](https://user-images.githubusercontent.com/32238555/175761346-f0b48556-eb1c-4e85-a690-5bf6dac5e011.png)

Once you select a preset, the visuals of the game should be much better (or not if you think my shaders look bad I guess). If the visuals did not change, there was probably a compilation error from following the instructions wrong. Check out the Log tab to see the error and fix it.

## Adjust Graphics Settings

Final Fantasy XIV's graphics settings can interfere with the appearance of AcerolaFX shaders. Make sure you go into the game's `System Configuration` and underneath `Display Settings` set `Full Screen Mode Gamma Correction` to `0` and adjust `Character Lighting` to personal preference. Lastly, go into `Graphics Settings` and disable `Screen Space Ambient Occlusion` so that it doesn't clash with the the `XeGTAO` AcerolaFX shader.

You're all set to play Final Fantasy XIV with AcerolaFX presets! If you'd like to learn the specifics of each shader effect for gposing, be sure to read the [user guide](https://github.com/GarrettGunnell/AcerolaFX/wiki/User-Guide)!