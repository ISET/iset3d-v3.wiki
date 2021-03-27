The purpose of **ISET3d** is to enable the user to programmatically control the parameters and rendering of PBRT files within Matlab.
The ISET3d workflow is:

* Read a PBRT scene text file into an ISET3d recipe (piRead)
* Inspect and edit the scene and asset properties (thisR.set/get)
* Write out and render the recipe into a set of PBRT scene files (piWrite)
* Render the files, returning ISETCam scene and oi structs of radiance, depth, labels, illumination (piRender)

The PBRT scene text file syntax and properties are readable and well-described in the PBRT Book. 

## Reading

ISET3d processing starts by reading a scene file (text) using **piRead**. A wrapper function (piRecipeDefault) can be used to read in one of the 15 or so PBRT scenes that are stored in ISET3d (data/V3).

A very simple PBRT scene file is **data/V3/sphere/sphere.pbrt**.  

```
# Exported by PBRT exporter for Cinema 4D 
Transform [1.0 0.0 0.0 0  0.0 1.0 0.0 0  0.0 0.0 1.0 0  0.0 0.0 500.0 1]
Camera "perspective" "float fov" [72.4573146388] "float focaldistance" [2000.0] "float lensradius" [0]
Sampler "halton" "integer pixelsamples" [32]
Film "image" "string filename" ["sphere.exr"] "integer xresolution" [1280] "integer yresolution" [720]
Integrator "directlighting" "integer maxdepth" [5] "string strategy" "all"
WorldBegin
	# Default Material
	Material "uber" "rgb Kd" [0.100481509938 0.119280187622 0.139984897558] "float index" [1.333]
	Include "sphere_materials.pbrt"
	Include "sphere_geometry.pbrt"
WorldEnd
```

Some information is contained within the main scene file.  Typically this file also specifies an Include to auxiliary files (sphere_materials, sphere_geometry, and sometimes sphere_lights) about the assets (geometry), materials, and lights.

The **piRead** function returns an **ISET3d recipe**.  The recipe is a Matlab class that contains information read in from the PBRT files. The user edits the recipe to adjust many of the rendering, geometry, material, and lighting parameters.

#### File limitations
At this time we have the ability to render - but not edit - nearly all PBRT scenes.

PBRT scenes files created in the wild can be very complex; parsing these files to create the assets and other rendering parameters into a recipe is not straightforward. At this moment we can read files that are exported from a [Cinema 4d](Cinema4d) plugin which is part of the PBRT distribution, as well as files that are exported from [Blender](Blender). 

We have a plan to significantly expand the range of PBRT scenes we can read into recipes.  The idea is that we will use PBRT itself to read in the file, but with the 'toply' option set.  In that case PBRT re-writes the original PBRT scene into a standard format.  We will then parse the files that are output by the PBRT -toply option.  In this way, we should be able to load any file that PBRT can read and write out.  As this method is not yet implemented, we can't be sure how well it will work.  Hope spring eternal.

## Editing

The ISET3d representation of the scene is a Matlab class we call a **recipe**.  The recipe parameters specify the rendering, camera, sensor, assets, and material properties. The [Quick Start](ISET3d-starting) and related workflow sections provide information about how you can inspect and edit the recipe parameters.  We are trying to make all edits available via the set and get methods of the recipe.  If a recipe is thisR, the parameters can be revealed or edited using thisR.set(...) and thisR.get(...).

## Writing

When you are done editing, **piWrite** creates new versions of the original PBRT files but with the modified parameters.  These files are usually written out in the ISET3d local/ directory. The modified files, and their locations are stored in the recipe, will be the input that is rendered by the PBRT Docker container.  

## Rendering
The modified PBRT files in the ISET3d/local directory is rendered by calling **piRender**.  The parameters to piRender specify the return options, which include radiance or irradiance data, a depth image, or a metadata labels about the scene objects and materials. 

If the recipe includes a lens, then the returned data are irradiance and in the fomrat of an ISETCam optical image (oi).  If the recipe specifies a pinhole, then the returned data are radiance in the format of an ISETCam scene (scene).

Over time [the scenes we create](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf) have become increasingly elaborate.  In addition to expanding the set of PBRT scenes we can read, we are also working towards building a database of graphics assets and related resources for experimental testing.  Here is an example of a fairly complicated scene rendered using ISET3d.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene2.png" width="500" height="281">
</p>

