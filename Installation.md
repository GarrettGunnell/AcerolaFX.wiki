## Install ReShade

ReShade is a generic post processing injector for games, it allows my shaders to execute and modify the final output of the game before it's displayed to you.

Go to [this](https://reshade.me/#download) website and download the `ReShade with full add-on support` version. **If you do not get this version, my shaders will display a black screen.**

*When installing, ReShade will warn you that this can get you banned from multiplayer games. Do not worry about this as the final fantasy xiv community team has openly stated that ReShade is not a bannable offense. But, if you're a streamer, you may want to tread carefully.*

When asked what exe to attach to, choose `ffxiv_dx11.exe`

## Download AcerolaFX

Now you need to download the AcerolaFX shaders, presets and textures [here](https://github.com/GarrettGunnell/AcerolaFX/releases) of the latest release.

Extract the contents to get three folders `Presets`, `Shaders` and `Textures`. 

## Place Files In The Right Place

First you want to navigate to this folder: `C:\Program Files (x86)\Steam\steamapps\common\FINAL FANTASY XIV Online\game`

*If you do not play ff14 through steam then your file path will probably look something like `C:\Program Files (x86)\SquareEnix\FINAL FANTASY XIV Online\game`*

ReShade has placed two folders into the `game` folder of Final Fantasy XIV, `reshade-presets` and `reshade-shaders`.

The first thing you want to do is place the contents of the AcerolaFX `Presets` folder into the `reshade-presets` folder like so:
![folder1](https://user-images.githubusercontent.com/32238555/217424275-cd69f151-cf32-4174-be7a-ec59be62539d.png)



Then we go back up to the `game` folder and navigate into `reshade-shaders`. This folder contains two folders, `Shaders` and `Textures`.

You want to place the contents of the AcerolaFX `Shaders` folder into the `reshade-shaders` `Shaders` folder, like so:

![folder2](https://user-images.githubusercontent.com/32238555/217425061-b4660527-7108-41f8-8f6c-8c2655982ea7.png)

Then do the same for the `Textures` folder, like so:

![folder3](https://user-images.githubusercontent.com/32238555/217425355-684e5d2d-8d83-47c1-83fa-b76b5f8b0524.png)

## Start The Game

Next, start the game! You should see a ReShade overlay telling you to press a specific button to bring up the ReShade overlay. Skip or do the tutorial, and then open up the preset dropdown menu to select the AcerolaFX preset you would like to use.

![overlay](https://user-images.githubusercontent.com/32238555/217426574-83291d34-46b2-4157-b3ec-1a11c59dbf1c.png)

Once you select a preset, the visuals of the game should be much better (or not if you think my shaders look bad I guess).

## Final Fantasy XIV: Dawntrail

With the release of Dawntrail and the graphics update, Final Fantasy XIV's depth buffer is now reversed. In order for my shaders to work properly, you must change the global preprocessor definition `RESHADE_DEPTH_INPUT_IS_REVERSED` from `0` to `1` as shown below:

![image](https://github.com/GarrettGunnell/AcerolaFX/assets/32238555/ecb4132d-a8be-4772-a237-737ab009d16c)


### Quick Troubleshooting

* **The preset did not enable any shaders!!!!!**
* * This means that the presets cannot find the shaders to enable, double check that my shaders are in the right spot with the proper file structure and restart the game.

* **It's a black screen!!!!!** alt. **My screen is flickering!!!!!**
* * This means you did not download the version of reshade with full add on support. Please go and uninstall reshade and then reinstall with the proper download from their website.

## Adjust Graphics Settings

Final Fantasy XIV's graphics settings can interfere with the appearance of AcerolaFX shaders. Make sure you go into the game's `System Configuration` and underneath `Display Settings` set `Full Screen Mode Gamma Correction` to `0` and adjust `Character Lighting` to personal preference. Lastly, go into `Graphics Settings` and disable `Screen Space Ambient Occlusion` so that it doesn't clash with the the `XeGTAO` AcerolaFX shader.

You're all set to play Final Fantasy XIV with AcerolaFX presets! If you'd like to learn the specifics of each shader effect for gposing, be sure to read the [user guide](https://github.com/GarrettGunnell/AcerolaFX/wiki/User-Guide)!

You can do amazing things such as this:
![2023-02-04_03-21-47-448_VideoExamples](https://user-images.githubusercontent.com/32238555/217427460-279f5e5a-0777-4b6c-a81d-30107b058fd6.png)