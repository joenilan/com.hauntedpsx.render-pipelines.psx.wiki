## Helpful Info

[What is a volume?](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@7.3/manual/Volumes.html)

[What are volume overrides?](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@7.3/manual/Volume-Components.html)

***

## Quality Override Volume
* **Is PSX Quality Enabled** - (bool) Controls whether or not the PSX + CRT simulation is rendering.

## Camera Volume
* **Frame Limit Enabled** - Controls whether or not to limit rendering frame rate. Set to false to allow the render pipeline to render as high of an FPS as the system will support. Set to true to specify a target frame rate. Useful for simulating feeling of slower PSX era games, or to simulate video (30 fps) or film (24 fps).
* **Frame Limit** - Controls the target frame rate when frame limit is enabled.
* **Aspect Ratio Mode** - Conrols how the aspect ratio of the camera is handled. Free mode will render the frame at the native aspect ratio of the window. Locked mode will force the camera to render at the exact aspect ratio specified by the Rasterization Resolution parameters. Locked is useful if you want to force the screen into 4:3 for a more authentic PSX experience, or into an ultra wide mode for cinematics.
* **Rasterization Resolution X** - Controls the pixel width of the framebuffer that objects are rendered to. i.e: to simulate PSX Mode 0 rendering, set this to 256. If Aspect Ratio Mode is set to Free, this value is treated as a target, rather than an absolute resolution. HPSXRP will automatically adapt the true resolution of it's framebuffer to correctly match the screen aspect ratio, while keeping the pixel density of the target specified here.
* **Rasterization Resolution Y** - Controls the pixel height of the framebuffer that objects are rendered to. i.e: to simulate PSX Mode 0 rendering, set this to 240. If Aspect Ratio Mode is set to Free, this value is treated as a target, rather than an absolute resolution. HPSXRP will automatically adapt the true resolution of it's framebuffer to correctly match the screen aspect ratio, while keeping the pixel density of the target specified here.
* **Depth Buffer Enabled** - Controls whether or not a depth buffer is used during rendering.
Set to true to ensure pixel perfect sorting for opaque objects. Set to false for a more authentic PSX look, as PSX hardware did not have a depth buffer.
Setting to false will also trigger draw calls to render back to front, which approximately gives you correct sorting, but will still have failure cases.
Disabling the depth buffer also comes at a performance cost, as back to front rendering will trigger more pixels to be shaded compared to a depth buffer and front to back rendering.
* **Clear Depth Before UI Rendering** - Controls whether or not the depth buffer is cleared before rendering world space UI. Clearing the depth buffer before rendering world space UI is useful for stopping UI from clipping against world geometry, while still allowing the UI to be rendered at the rasterization resolution.

## Precision Volume
* **Geometry** - (float 0.0 - 1.0) Controls the vertex precision. Lower values creates more vertex jitter + snapping.
* **Color** - Controls the color precision. Lower values creates more color banding along gradients.
* **Chroma** - Controls the amount of chroma shift that is visible within color precision banding steps. A value of 1.0 adds precision in the green channel, useful for simulating a 5:6:5 style color space. This also means grayscale values will always have a chroma tint, creating a grungier look. A value of 0.0 gives you consistent precision across R, G and B channels, grayscale values with no chroma tint.
* **Alpha** - Controls the alpha precision. Lower values creates more alpha (opacity) banding along fades.
* **Affine Texture Warping** - Controls the amount of affine texture warping to apply. A value of 1.0 creates the most warping, and is most accurate to PSX hardware. A value of 0.0 creates no warping, uvs are perspective correct.
* **Framebuffer Dither** - Controls the amount of dither applied between banding steps. A value of 1.0 fully breaks up banding (at the cost of dither noise). A value of 0.0 applies no dither, so banding artifacts from low precision color / alpha are fully visible. Framebuffer banding will be dithered between using framebufferDitherTex specified in the PSXRenderPipelineResources.
* **Draw Distance** - Controls the max distance (in meters) that triangles will render.

## Lighting Volume
* **Lighting Is Enabled** - Controls whether lighting is enabled or disabled.
* **Baked Lighting Multiplier** - Controls the strength of the baked lighting information when applied to the mesh. 
* **Vertex Color Lighting Multiplier** - Controls the strength of the vertex colors when applied to the mesh.
* **Dynamic Lighting Multiplier** - Controls the intensity of dynamic lighting when applied to the surface. Set to 0.0 to globally disable dynamic light sources.
* **Dynamic Lights Max** - Controls the maximum number of realtime light sources that can be active within the viewport. If the scene light count exceeds this, lights will be discarded.
* **Dynamic Lights Max Per Object** - Controls the maximum number of realtime light sources that can affect a single object. Any lights that exceed this count will be discard. Reduce this value to improve performance. Increase this value to potentially improve quality.

## Fog Volume
* **Enabled** - Controls whether or not fog is enabled.
* **Fog Falloff Mode** - Controls the shape of the fog falloff.
* **Color** - Controls color (and opacity) of global distance fog.
* **Precision Alpha** - Controls the fog alpha precision. Lower values creates more alpha (opacity) banding along fog fade.
* **Alpha Dither Texture** - Specifies the texture to use for dithering fog alpha (opacity) between precision alpha banding steps.
* **Alpha Dither** - Controls the amount of dither applied between fog precision alpha banding steps. A value of 1.0 fully breaks up banding (at the cost of dither noise). A value of 0.0 applies no dither, so banding artifacts from low precision fog alpha are fully visible.
* **Distance Min** - Controls the distance that the global fog starts.
* **Distance Max** - Controls the distance that the global fog ends.
* **Height Falloff Enabled** - Controls whether or not the fog falls off vertically, in addition to in depth.
* **Height Min** - Controls the height that fog reaches full opacity. Only has an effect if Height Falloff Enabled is true.
* **Height Max** - Controls the height that fog reaches zero opacity. Only has an effect if Height Falloff Enabled is true.
* **Secondary Fog Layer Enabled** - Controls whether or not to apply a second layer of fog. A second layer can be useful for simulating soft global fog, in addition to sharper, low hanging height fog. Computing a second fog layer comes at additional cost and should be disabled when not necessary.
* **Fog Falloff Mode Secondary** - Controls the shape of the fog falloff.
* **Color Secondary** - Controls color (and opacity) of global distance fog.
* **Distance Min Secondary** - Controls the distance that the global fog starts.
* **Distance Max Secondary** - Controls the distance that the global fog ends.
* **Height Falloff Enabled Secondary** - Controls whether or not the fog falls off vertically, in addition to in depth.
* **Height Min Secondary** - Controls the height that fog reaches full opacity. Only has an effect if Height Falloff Enabled is true.
* **Height Max Secondary** - Controls the height that fog reaches zero opacity. Only has an effect if Height Falloff Enabled is true.

## Tonemapper Volume
* **Enabled** - Controls whether or not Tonemapping is enabled. Disabled is more faithful to PS1 content, as tonemapping was not popularized in games at the time. Enabled gives more creative control.
* **Contrast** - Controls the contrast of the tonemapper.
* **Shoulder** - Controls speed at which raw (radiance) values approach a tonemapped pixel value of 1.0.
* **Graypoint In** - Controls the raw (radiance) value to place our graypoint compensation handle. Useful for ambient room light compensation.
* **Graypoint Out** - Controls the output pixel valute to transform our graypoint compensation handle to. Useful for ambient room light compensation.
* **Whitepoint** - Controls the raw (radiance) value at which the tonemapper will clip to 1.0.
* **Cross Talk** - Controls the amount of cross talk of the R, G, B color channels. High cross talk causes bright colors to saturate towards white. Low cross talk causes bright colors to saturate towards it's pure hue.
* **Saturation** - Controls global saturation of image. 0.0 applies no saturation modification (raw image). -1 is fully desaturated. 1 is max saturation.
* **Cross Talk Saturation** - Controls saturation of the cross talk.

## Cathode Ray Tube Volume
* **Enabled** - Controls whether or not the CRT simulation is enabled.
* **Bloom** - Controls the overall strength of the spatial ghosting across pixels.
* **Grate Mask Mode** - Controls the R, G, B grate mask pattern.
* **Grate Mask Texture** - Controls the R, G, B grate mask pattern using this texture's R, G, B values.
* **Grate Mask Scale** - Controls the scale of the RGB color matrix.
* **Scanline Sharpness** - Controls the sharpness of the scanline overlay.
* **Image Sharpness** - Controls the sharpness of the image displayed on the virtual CRT.
* **Bloom Sharpness X** - Controls the sharpness (width) of bloom (spatial ghosting) horizontally.
* **Bloom Sharpness Y** - Controls the sharpness (height) of bloom (spatial ghosting) vertically (across scanlines).
* **Noise Intensity** - Controls the intensity of the simulated analog noise in the video signal.
* **Noise Saturation** - Controls the Saturation of the simulated analog noise in the video signal. A value of 0.0 will produce pure place and white noise.
* **Grate Mask Intensity Min** - Controls the blackpoint of the RGB color matrix cells.
* **Grate Mask Intensity Max** - Controls the whitepoint of the RGB color matrix cells.
* **Barrel Distortion X** - Controls the intensity of the simulated CRT barrel distortion (fish bowl effect) horizontally.
* **Barrel Distortion Y** - Controls the intensity of the simulated CRT barrel distortion (fish bowl effect) vertically.
* **Vignette** - Controls the amount of image darkening that occurs at the side of the CRT screen.

## Compression Volume
* **Enabled** - Controls whether or not to apply an MPEG4 / JPEG-style video block compression post processing effect.
* **Weight** - Blends between the compressed image, and the raw uncompressed image. A value of 0.0 is the raw uncompressed image, a value of 1.0 is the full compressed image.
* **Accuracy** - Controls the accuracy of the final block compression compared to the original image. Decrease value to add more compression artifacts.
* **Mode** - Set to Accurate to perform block compression on all three channels. Set to Fast to only perform block compression on the image luminance, chroma is just discretized. In sRGB colorspace setting, luminance is the Green channel.
* **Colorspace** - Controls the color space block compression + discretization is performed in. Different color spaces provide different perceptual accuracy. Artistically, use this parameter to fine tune the chrominance of color error that is introduced.

## Sky Volume
* **Sky Mode** - Controls the mode the sky is rendered in.
    * **Fog Color** - Fills the sky with the fog color defined in the Fog Volume. Useful for smooth blending between fog and sky.
    * **Background Color** - Fills the sky with the background color defined on your Camera.
    * **Skybox** - Fills the sky with the Skybox Texture specified on this Sky Volume.
    * **Tiled Layers** - Renders the sky using two 2D textures, projected onto an ellipsoid, tiled, scrolled, and blended. Useful for emulating Quake-era skies.
* **Framebuffer Dither Weight** - Controls the amount of dither applied to the sky between precision steps. A value of 0.0 will apply no dither to the sky. A value of 1.0 will apply the maximum amount of dither specified in the PrecisionVolume settings.
* **Sky Rotation** - Rotation of sky in euler degrees.
* **Texture Filter Mode** - Currently only available in SkyMode.TiledLayers. Same behavior as Texture Filter Mode on materials. Controls how the Sky textures are filtered.
    * **TextureFilterMode.TextureImportSettings** - The standard unity behavior. Textures will be filtered using the texture's import settings.
    * **TextureFilterMode.Point** - Forces PSX era nearest neighbor point sampling, regardless of texture import settings.
    * **TextureFilterMode.PointMipmaps** The same as TextureFilterMode.Point but supports supports point sampled lods via the texture's mipmap chain.
    * **TextureFilterMode.N64** Forces N64 era 3-point barycentric texture filtering.
    * **TextureFilterMode.N64MipMaps** The same as TextureFilterMode.N64 but supports N64 sampled lods via the texture's mipmap chain.
* **Skybox Texture** - Accepts Cubemap Textures. Available / used only in SkyMode.Skybox.