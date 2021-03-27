The ISET3d workflow:

* Read a PBRT scene text file into an ISET3d recipe (piRead)
* Inspect and edit the scene and asset properties (thisR.set/get)
* Write out and render the recipe into a set of PBRT scene files (piWrite)
* Render the files, returning ISETCam scene and oi structs of radiance, depth, labels, illumination (piRender)

The PBRT scene text file syntax and properties are readable and well-described in the PBRT Book. 

The purpose of **ISET3d** is to enable the user to programmatically control the parameters and rendering of the PBRT files within Matlab.

## Reading

ISET3d processing starts by reading a scene file (text) using **piRead**. An example of a very simple PBRT scene file is **data/V3/sphere/sphere.pbrt**.  The information to render a sphere is included inside that file.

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
The **piRead** function returns an **ISET3d** recipe that stores the critical information in the PBRT files. The user edits the recipe to control the scene. 

#### File limitations
We have the ability to render - but not edit - nearly all PBRT scenes.

But PBRT scenes files can be very complex, and parsing these files into recipes is not straightforward. At this moment we have limited ability to read PBRT files. We can read files that are exported from a [Cinema 4d](Cinema4d) plugin which is part of the PBRT distribution, as well as files that are exported from [Blender](Blender). We are working on a plan to significantly expand the range of PBRT scenes we can read into recipes.

## Editing

The ISET3d representation of the scene is called a **recipe**.  Its contents define the rendering, camera, sensor, assets, and material properties. The [Quick Start](ISET3d-starting) and subsequent workflow sections provide information about how you can inspect and edit the recipe. Through the recipe, you control a wide range of parameters.  

When you are done, you use **piWrite** to write out new versions of the PBRT files.  These are the files that will serve as the new input to be rendered by the PBRT Docker container.  The Docker container is run from within Matlab and returns its output to a Matlab variable.

## Rendering

The recipe is rendered using **piRender**.  You can specify whether you would like a radiance image, or a depth image, or a set of labels. This function returns Matlab structures that can be used with ISETCam and ISETBio.  Here is an example of a fairly complicated scene rendered using ISET3d.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene2.png" width="500" height="281">
</p>

Over time [the scenes we create](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf) have become increasingly elaborate.  In addition to expanding the set of PBRT scenes we can read, we are also working towards building a database of graphics assets and related resources for experimental testing.
