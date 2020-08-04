Installing the HPS1RP has been made simple so you can quickly jump in and start. 

**Before beginning the installation steps, ensure your Unity project is closed to decrease the risk of an issue occurring.**

This installation process requires **Git ** and **Git LFS** to be installed on your system. Make sure both are up to date before attempting installation of HPSXRP. A number of users have encountered problems in the past due to use of **old versions** of **Git ** and / or **Git LFS**.

On Windows, Git can be downloaded and installed here: [https://git-scm.com/download/win](https://git-scm.com/download/win)
When installing, when you reach the **Select Components** screen in the install wizard, sure **Git LFS** is selected. 

***

In order to install in your project you'll want to:
1. Open the text file located in ``[Your Project Directory]/Packages/manifest.json``
2. Inside of the "dependencies" json object, add the line: ``"com.hauntedpsx.render-pipelines.psx":"https://github.com/pastasfuture/com.hauntedpsx.render-pipelines.psx.git"``
3. Save the file
4. Open your project in Unity. It will automatically download the package from github and install it.
5. You will now see a HauntedPS1 menu on your menu bar at the top of the Unity window. Click on: ``HauntedPS1 -> Create Haunted PS1 Render Pipeline Asset``
6. You will now see a PSXRenderPipelineAsset.asset file in your "Assets" folder. You can move this wherever you want.
7. Go to ``Edit -> Project Settings -> Graphics -> Scriptable Render Pipeline Settings``
8. Select the PSXRenderPipelineAsset.asset file you created in step 6 and drag it into the property field in the inspector window displayed in step 7.

***

If the render pipeline was set up correctly, your editor window might look slightly different. Continue on to [Setting Up A Basic Scene](https://github.com/pastasfuture/com.hauntedpsx.render-pipelines.psx) to learn how to start using the render pipeline in your project.
