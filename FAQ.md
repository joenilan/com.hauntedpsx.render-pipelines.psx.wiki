This page includes some frequently asked questions, and other tips that couldn't easily fit into any specific category.

***

## Does the render pipeline work with linear color space?

Unlike other render pipelines, HPSXRP does not currently support Unity's linear vs gamma color space options. It expects you to have it set to gamma (for simplicity), but it does all the correct color management for linear in the shaders.

## Do I need to use the Universal Render Pipeline template in Unity Hub?

Creating a new project with the URP template can sometimes use an older version of the scriptable render pipeline, which might not be supported by this render pipeline. It is recommended that you create your project using the basic 3D template.

## I just updated the render pipeline and nothing is visible, what do I do? ##

Restart Unity.