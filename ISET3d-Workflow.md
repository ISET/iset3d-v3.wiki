The ISET3d workflow:

* Read a PBRT scene text file into Matlab, 
* Inspects and edit the scene properties, and
* Write out and render a modified PBRT scene that returns
  *  scene spectral radiance or irradiance,
  *  a depth map, 
  *  labels of the materials and objects, or
  *  an illumination map. 

The PBRT scene text files are readable and well-described in the PBRT Book. **ISET3d** enables the user to programmatically control the parameters of the PBRT files within Matlab.

## Why we built this toolbox

We are vision scientists interested in natural scenes, optics and visual perception. We need to specify the physical units of the scenes, optics, and sensors in vision models. If you have worked with the wonderful artistry of the computer graphics community, you may be aware that their amazing images are designed to be appreciated by the eye, not for quantitative scientists. **ISET3d* helps to bridge that gap by specifying the critical units throughout the rendering calculations.

We use **ISET3d** to generate 3D scenes with many objects, textures, surfaces, and lights.  We also experiment with different types of optics, including models of the human eye, multi-element spherical lens, certain types of aspherics, and microlens arrays that are used in certain types of light field cameras. Our applications range from autonomous driving, medical imaging, and vision science. 

The remainder of this page briefly adds a little more depth to the three components listed above - the PBRT scene, the ISET3d methods for editing scenes, and the Docker methods for rendering the scene. The entire Wiki is a deeper dive into different aspects of these components.

## PBRT input

The [PBRT book](https://www.pbrt.org) and this [link describing pbrt file formats](https://www.pbrt.org/fileformat-v3.html#overview) are important for understanding the parameters that control PBRT rendering. Please look to those original sources for definitive information about PBRT. 

PBRT processing starts by reading a scene file (text).  An example of a very simple PBRT scene file is **data/V3/teapot/sphere.pbrt**.  The information to render a sphere is included inside that file.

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

The scene PBRT file (**sphere.pbrt**) contains "Include" statements that incorporate other files. In ISET3d the most common files are named **sceneName_geometry.pbrt** and **sceneName_material.pbrt**. Additional resource files for rendering textures and spectral power distributions are in local directories. Many scenes use **exr** files to define the skymap.

The first step in ISET3d is to read in the scene files (**piRead**), potentially following through the Include files.  Reading these files returns the ISET3d recipe object.  The Matlab recipe stores the critical information in these files so that the user can manipulate them.  

PBRT allows the user to write very complex, almost free-form, scene text files.  Parsing these files is not straightforward, and at this moment we have limited ability to read the full world of PBRT files.

We can read files that are exported from a [Cinema 4d](Cinema4d) plugin which is part of the PBRT distribution, as well as files that are exported from [Blender](Blender). These methods are described in more detail elsewhere in the wiki.  We are working at expanding the range of scenes we can read in (ask Zhenyi Liu).

### Editing the rendering and scene properties

The Matlab representation of the scene is organized within the recipe into rendering, camera, sensor, assets, and material properties. The [Quick Start](ISET3d-starting) and subsequent workflow sections provide information about how you can inspect and edit the recipe. Through the recipe, you control a wide range of parameters.  

When you are done, you use **piWrite** to write out new versions of the PBRT files.  These are the files that will serve as the new input to be rendered by the PBRT Docker container.  The Docker container is run from within Matlab and returns its output to a Matlab variable.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/workflow_drivingScene.png" width="500" height="281">
</p>

Over time [the scenes we create](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf) have become increasingly elaborate.  We are also working towards building a database of graphics assets and related resources by (a) converting graphics assets from other programs into Cinema4D, (b) making sure the parts are labeled and the units are correct, and then (c) invoking the PBRT plugin to write out the scene, geometry and material files.
