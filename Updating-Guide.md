**Before beginning the installation steps, ensure your Unity project is closed to decrease the risk of an issue occurring.**

***

In order to update your version of the HPS1RP, follow these steps:
1. Open the text file located in ``[Your Project Directory]/Packages/manifest.json``
2. Near the bottom of the text file, there should be a section labeled "lock". Inside of it, you need to delete a section of code that looks like this:

```
"com.hauntedpsx.render-pipelines.psx": {
  "revision": "HEAD",
  "hash": "6f4385bc5cb359fa9196d705af29dc686c51d2db"
}
```

3. Save the file.
4. Open your project in Unity. It will automatically download the package from github and install it.

***

Doing this should fetch the most recent version of the HPS1RP and install it into your project.