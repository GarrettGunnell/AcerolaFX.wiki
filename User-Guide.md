Welcome to the **AcerolaFX** user guide! Here you will find a detailed description of each effect and what each setting does.

If you are unfamiliar with GShade, you can customize shader effect options by bringing up the overlay and messing with the numbers in the bottom left. <br>

![GShade](https://user-images.githubusercontent.com/32238555/175761527-2b0cf276-594a-4910-bf61-4fe825a560ca.png)

Many of the AcerolaFX options are boxes that can be clicked and dragged to smoothly change values. You can double click these boxes to input a specific number if you want, and you can right click the box to reset the value back to its default which is very useful for quickly comparing different values. Additionally, you can click and drag the shader effects themselves around to change the order in which they execute (order matters) or enable/disable effects to your liking.

## AcerolaFX Basics

The AcerolaFX shaders operate on an injected HDR buffer which lies inbetween the GShade buffer and the AcerolaFX shaders, this is why the shaders are incompatible with GShade effects written by other authors because they write to different output textures. This limitation means that all AcerolaFX shaders must go inbetween the `AcerolaFXStart` effect and the `AcerolaFXEnd` effect, as these shaders are responsible for inputting and outputting the proper buffers. The tradeoff is a completely legitimate HDR pipeline in which high dynamic range pixel values are genuinely preserved between shader passes and not faked like with other GShade effects. 

With AcerolaFX, every single effect is completely modular and can be combined in different ways to create different render pipelines. Effects can be optionally cloned and reused to further stylize or make advanced combinations.

An example AcerolaFX pipeline looks like so: <br>
![pipeline1](https://user-images.githubusercontent.com/32238555/175762348-5d18ebb4-ca9a-4b46-a15e-bb39adc02094.png)

This pipeline will apply fog, then color correct, and then gamma correct. This pipeline is optionally LDR, if you disable HDR for the color corrector. You can see the result of this pipeline [here](https://imgsli.com/MTE0MDU3).

A more advanced pipeline looks like so: <br>
![pipeline2](https://user-images.githubusercontent.com/32238555/175762879-ec4cf1eb-3a56-4286-bda6-a00ca7905f54.png)

This pipeline applies ambient occlusion, fog, bloom, a blend factor, color correction in HDR, auto exposure and tone mapping to bring the colors back to LDR, color correction in LDR, another blend factor, adaptive sharpness, depth of field, a dither to reduce the color palette, another color correction for the dither, then 2 sharpness passes to accentuate dithered pixel borders, then gamma correction to darken shadows. You can see the result of this pipeline [here](https://imgsli.com/MTE0MDU2). This is over stylized for the sake of demonstration, but I hope it shows the power of AcerolaFX.

Continue reading for a description of each effect!

## Fog

This is simple depth based fog which can be used to convey distance or tint distant objects. Fog is not recommended for gameplay as the fog color will not be realistic or good looking in all cases, but can make gpose shots look much nicer.

### Variables

`Fog Color`: This is the color of the fog

`Fog Factor Mode`: This is the method by which fog is calculated
* `Exp`: This mode calculates the fog with a soft curve and never reaches full opacity.
* `Exp2`: This mode calculates the fog with a harsh curve and reaches full opacity if dense enough.

`Fog Density`: The density of the fog. Lower the value to reduce the strength of the fog or increase to max to create interesting flat colors in the distance.

`Fog Offset`: This offsets the point at which fog becomes applied, if you want the fog to be further out then increase this.

#### Advanced Settings

`Camera Z Projection`: This value represents the maximum depth of the camera and will visibly change fog depth.

## Bloom

Bloom is a cinematic effect for simulating light overwhelming the camera. Bright pixels are isolated, blurred, and then added back to the screen to accentuate lights and other highlights. Bloom is not recommended for gameplay since the game already has bloom, additionally it's very difficult to find settings that look good for general gameplay without producing tons of artifacts. Keep it for gpose!

### Variables

`Threshold`: This is the luminance threshold for pixels to be considered bright enough to be bloomed. A higher value means pixels must be very bright to be bloomed.

`Soft Threshold`: This is the soft threshold for the luminance curve, a higher value softens the threshold and allows more pixels through the pre-filtering.

#### Advanced Settings

`Down Sample Delta`: This is the offset for pixel coordinates when down sampling the bloom render during blurring, extreme values may result in interesting effects.

`Up Sample Delta`: This is the offset for pixel coordinates when up sampling the bloom render during blurring, extreme values may result in interesting effects.

#### Color Correction

This is a copy of the `Color Correction` effect allowing you to color correct and make modifications to the filtered bloom render before it is blended back into the screen. You may also change the method by which the bloom is blended similar to the `Blend` shader effect.

### Preprocessor Directives

`DEBUG_BLOOM`: Set this to `1` if you would like to see the bloom that is being applied to the screen.

`NUM_DOWNSCALES`: This is the amount of blurring done to the filtered bloom pixels, higher numbers will result in a blurrier bloom render up to a maximum of 8.

`SAMPLE_SKY`: If set to `1` then the sky will be included when filtering pixels.

## Blend

This shader emulates the functionality of photoshop layer blend modes such as Overlay. You can blend a flat color or the render with itself to accentuate highlights, shadows, or both to create contrast.

### Variables

`Blend Mode`: This is the formula to be used when blending.
* `No Blend`: This makes the effect do nothing.
* `Add`: This linearly adds the color or render to itself to brighten the screen.
* `Multiply`: This multiplies the color or render with itself to bring down darker colors.
* `Screen`: This inversely multiplies the color or render with itself to bring up brighter colors.
* `Overlay`: This applies `Multiply` to dark pixels and applies `Screen` to brighter pixels to accentuate contrast.
* `Hard Light`: This is like `Overlay` except a bit harsher.
* `Soft Light`: This is like `Overlay` except it is softer on brighter pixels so they do not get as bright.
* `Color Dodge`: This very harshly brightens pixels to accentuate highlights.
* `Color Burn`: This very harshly darkens pixels to accentuate shadows.
* `Vivid Light`: This applies `Color Dodge` to dark pixels and `Color Burn` to light pixels to harshly accentuate contrast.
* `Acerola Light`: A softer version of `Vivid Light` that crushes mid-tones.

`Blend Color`: The color to be optionally blended with the image.

`Use Color`: Enable if you want to blend with the color defined above instead of the image.

`Blend Strength`: The strength of the blend, `0` means no blend, `1` means a full blend.

`Blend Sky`: Whether or not the sky should be included in the blending.

## Color Correction

This is a fully functional color corrector for correcting in HDR or LDR. Brighten, darken, saturate, filter, white balance, and accentuate colors in any way you want. Clone this effect to chain color corrections for desired results if needed.

### Variables

`HDR`: This toggles whether pixels can exceed their traditional maximum of `1.0` allowing for a wider range of color representation and accuracy.

#### Color Correct

`Exposure`: Exposure is multiplied with the color to simulate the amount of light entering the camera.

`Temperature`: This value white balances the image to make colors warmer or cooler, negative values are cooler and positive values are warmer.

`Tint`: This value tints the white balanced colors.

`Contrast`: This adjusts the gain (slope) of the color, each color channel can be adjusted. Set a color to 0 if you want it to be always equal to `Linear Mid Point` aka monochromatic.

`Linear Mid Point`: This adjusts the mid point of the contrast calculation, if the darkest pixel value is `0` and the brightest is `1`, then the midpoint would be `0.5` or half the `Exposure` value.

`Brightness`: This value adds or subtracts to the individual color channels to accentuate specific colors or brighten/darken the image.

`Color Filter`: This color is multiplied with every pixel to filter the image towards that color.

`Color Filter Intensity`: This value is multiplied with `Color Filter` to allow for HDR color filtering, this also doubles as a secondary `Exposure` in functionality.

`Saturation`: Adjusts the intensity of each color channel, 0 is desaturated and values that exceed 1 will result in more vibrant colors.

## Auto Exposure

Auto exposure is what makes the game playable in HDR, it prevents the screen from getting too bright or too dark and adjusts the exposure to compensate. Auto exposure works by generating a luminance histogram of the image and then calculating an average luminance from the histogram to use for exposure compensation. Low luminance averages will brighten and high luminance averages will darken.

### Variables

`Min Log Luminance`: This is the minimum histogram luminance value. Lower values of this will result in darker auto exposure.

`Max Log Luminance`: This is the maximum histogram luminance value. Lower values of this will result in brighter auto exposure.

#### Advanced Settings

`Tau`: This controls how quickly the auto exposure adjusts to luminance changes.

`Sensitivity Constant 1`: This is the first number in a ratio between itself and `Sensitivity Constant 2`. The greater the difference between these numbers, the darker the auto exposure.

`Sensitivity Constant 2`: Same as above

`Calibration Constant`: I'm not gonna lie I don't really know what this represents but higher values make the screen brighter and lower values make the screen darker.

`Lens Attenuation`: This represents how much the lens reduces light that enters the camera, higher values mean brighter images.

## Tonemapping

Tonemapping is the conversion of HDR into LDR and is necessary in any HDR rendering pipeline. This conversion is achieved with several different tonemapping operators, all of which have different results.

### Variables

`Tonemapper`: The tonemapping operator to use.
* `RGB Clamp`: This clamps any value that exceeds `1` to `1` without any real tonemapping.
* `Hill ACES`: The default filmic curve of Unreal Engine, used in many AAA games for its ease of use.
* `Narkowicz ACES`: An approximation of the above curve which is much brighter and vibrant. 
* `Reinhard Extended`: A popular tonemapping operator that selectively color burns high value pixels based on a defined white point.
* `Hable`: A completely customizable filmic tonemapping curve created by Naughty Dog for Uncharted 2.

#### Reinhard Extended

`White Point`: This represents the value of white in your HDR color space, it's okay to choose random values until you like one.

#### Hable

`Shoulder Strength`: The strength of the shoulder of the color curve, low strength will bring brighter colors down much more.

`Linear Strength`: The length of the linear section between the shoulder and toe. Lower values will have higher contrast.

`Linear Angle`: The slope of the linear section between the shoulder and toe.

`Toe Strength`: The strength of the toe of the color curve, low strength will be less oppressive on dark colors.

`Toe Numerator`: The numerator of the toe, the ratio of this with the `Toe Denominator` will control how the curve affects dark colors.

`Toe Denominator`: Same as above.

`Linear White Point`: The value of white in your HDR color space (e.g. if I make no corrections other than increasing exposure to 2 then white would now be `1 * 2` = `2`).

#### Advanced Settings

`Debug HDR`: Enable this to view which pixels exceed 1.



