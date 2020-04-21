Unity's light baking systems have many different options to customize how they operate. However, for this render pipeline, some methods tend to work much better than others. Here we're going to show you how to set up your scene for baked lighting.

***

With your scene open, make sure you have the lighting window / tab open. If it isn't, you can open it by clicking ```Window > Rendering > Lighting Settings``` at the top of your Unity window.

In the Lighting Settings window, to get simple baked lighting working, you should

1. Make sure ```Realtime Global Illumination``` and ```Baked Global Illumination``` are both enabled. These are what give Unity the ability to use baked lighting rather than dynamic lighting.
2. Under the ```Mixed Lighting``` section, make sure your ```Lighting Mode``` is set to ```Baked Indirect```.

Make sure your meshes have ```Contribute Global Illumination``` set to true.

As long as your lights have their ```Mode``` set to ```Baked```, the lightmapper should be able to bake your scene lighting with minimal issues.

For more info regarding lightmap baking and working with blend probes, refer to [Unity's documentation on the subjects](https://docs.unity3d.com/Manual/Lightmapping.html).