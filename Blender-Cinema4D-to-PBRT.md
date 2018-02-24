There are individual assets on blendswap.  There are many car models (search on 'car', Any license).
I downloaded a car.

Install blender. [download](https://www.blender.org/download/)

Import the asset from blender

File | External Data | Unpack All Into Files

The unpacking produces the texture files.  In this case, a texture directory was created, but the texture files were 'png' or 'exr'.  They were not placed inside the textures directory.  

File | Export | FBX  (the export button is way up at the right)

You need to install Cinema 4D for the next step.  You need a license for the real thing, but they do provide a 30 day trial.

[Download Cinema 4D](https://www.maxon.net/en-us/try/demo-download/)  This could be the trial.
It will create a directory tree that includes a plugin directory.

Then you can copy the [PBRT V3 Cinema 4D exporter](https://github.com/mmp/pbrt-v3/tree/master/exporters/cinema4d) into the plugins module of Cinema 4D.  Just copy it from the repository to the plugins directory.

If the materials have a good name, we can assign the material characteristics to it from checking the appearance in Cinema 4D.  That has helpful button that shows the options.  Zhenyi has a plan to make a catalogue of the different material appearances and then we will assign them.

We could use a function that finds all of the Materials definitions in a PBRT scene and returns them.  The Materials could an array of objects that have a name and the several properties, which are Kd, Ks, RGB, ... and then we could set them and re-write them for a render.  Also SPD files.  In Cinema 4D it appears that the materials are all written out into a single file MakeNamedMaterial "name' .... properties ...

So, we should plan on that.

----

Zhenyi thinks that our scenes are in Maya, so we should probably also get Maya, and that has an export to FBX.  He will try that on the city scene, for example.