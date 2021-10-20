The purpose of **ISET3d** is to enable the user to programmatically control the parameters and rendering of PBRT files from within Matlab. ISET3d relies heavily on the Recipe class. Recipes encapsulate PBRT scenes that have been read in, along with information about how they should be modified and then rendered through an optical system.

The ISET3d workflow is:

* Read a PBRT scene text file into an ISET3d recipe (piRead)
  [By convention we use **thisR** as the variable name for the current recipe. That's not required, but will help you understand the code and documentation.]
* Inspect and edit the scene and asset properties (thisR.set/get)
* Write out and render the recipe into a set of PBRT scene files (piWrite)
* Render the files, returning ISETCam scene and oi structs that can include radiance, depth, labels, illumination (piRender)

The PBRT scene text file syntax and properties are readable and well-described in the PBRT Book. 

## Reading

ISET3d processing starts by reading a scene file (text) using **piRead**. A wrapper function (piRecipeDefault) can be used to read in one of the 15 or so PBRT scenes that are stored in ISET3d (data/V3). The **piRead** function returns an **ISET3d recipe**.  The recipe is a Matlab class that contains information from the PBRT files. The user edits the recipe to adjust the rendering, geometry, material, and lighting parameters.

The syntax of PBRT scenes is specified in the PBRT book. A simple PBRT scene file is **ISET3d/data/V3/sphere/sphere.pbrt**. 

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

This scene file contains information about the camera, rendering, and film. The file also contains Include calls to auxiliary files about the assets (sphere_geometry), materials and textures (sphere_materials).  Sometimes there is an Include about lights.  The Include files contain information that can be very large (geometry) or group specialized information that apply to the whole scene (materials, textures, and lights).

### Limitations
PBRT scenes files created in the wild can be very complex. Parsing these files to create their assets and other rendering parameters into a recipe is not straightforward. At this moment we can read files that are exported from a [Cinema 4d](Cinema4d) plugin which is part of the PBRT distribution, as well as files that are exported from [Blender](Blender). 

We have a plan to significantly expand the range of PBRT scenes we read into recipes.  We plan use PBRT with the 'toply' option to read in the file.  In that case PBRT re-writes the original PBRT scene into a standard format.  We will parse the files that are written by the PBRT -toply option.  In this way, we should be able to load any file that PBRT can read and write out. This idea has some challenges for us, and the method is not yet implemented.  Thus, we can't be sure how well it will work.  Hope springs eternal.

## Editing

The ISET3d representation of the information the PBRT scene files is contained in a Matlab class we call a **recipe**.  The recipe parameters specify the rendering, camera, sensor, assets, and material properties. The [Quick Start](ISET3d-starting) and related workflow sections provide information about how you can inspect and edit the recipe parameters.  We are trying to make all edits available via the set and get methods of the recipe.  If a recipe is thisR, the parameters can be revealed or edited using thisR.set(...) and thisR.get(...).

## Writing

When the user is done editing, **piWrite** creates new versions of the original PBRT files but with the modified parameters.  These files are usually written out in the ISET3d local/ directory. The locations of these modified files are stored in the recipe.  These files will be rendered by the PBRT Docker container.  

## Rendering
The modified PBRT files in the ISET3d/local directory are rendered by **piRender**.  The piRender parameters specify the data to be returned, which can include radiance or irradiance, a depth, and metadata labels about the scene objects and materials. 

If the recipe includes a lens, then the returned data are irradiance in the format of an ISETCam optical image (oi).  If the recipe specifies a pinhole, then the returned data are radiance in the format of an ISETCam scene (scene).

Over time [the scenes we create](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf) have become increasingly elaborate.  In addition to expanding the set of PBRT scenes we can read, we are also working towards building a database of graphics assets and related resources for experimental testing.  Here is an example of a fairly complicated scene rendered using ISET3d.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene2.png" width="500" height="281">
</p>

