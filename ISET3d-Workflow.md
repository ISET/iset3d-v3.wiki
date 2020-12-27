The ISET3d workflow:

* Read a PBRT scene text file into Matlab, 
* Inspects and edit the scene properties, and
* Write out and render a modified PBRT scene that returns
  *  scene spectral radiance or irradiance,
  *  a depth map, 
  *  labels of the materials and objects, or
  *  an illumination map. 

The PBRT scene text files are readable and well-described in the PBRT Book. **ISET3d** enables the user to programmatically control the parameters of the PBRT files within Matlab.

## PBRT scenes

The [PBRT book](https://www.pbrt.org) and this [link describing pbrt file formats](https://www.pbrt.org/fileformat-v3.html#overview) are important for understanding the parameters that control PBRT rendering. Please look to those original sources for definitive information about PBRT. 

PBRT processing starts by reading a scene file (text) using **piRead**. An example of a very simple PBRT scene file is **data/V3/teapot/sphere.pbrt**.  The information to render a sphere is included inside that file.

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
PBRT allows the user to write very complex, almost free-form, scene text files.  Parsing these files is not straightforward, and at this moment we have limited ability to read the full world of PBRT files. We can read files that are exported from a [Cinema 4d](Cinema4d) plugin which is part of the PBRT distribution, as well as files that are exported from [Blender](Blender). These methods are described in more detail elsewhere in the wiki.  We are working at expanding the range of scenes we can read in (ask Zhenyi Liu).

### Editing

The Matlab representation of the scene is organized within the recipe into rendering, camera, sensor, assets, and material properties. The [Quick Start](ISET3d-starting) and subsequent workflow sections provide information about how you can inspect and edit the recipe. Through the recipe, you control a wide range of parameters.  

When you are done, you use **piWrite** to write out new versions of the PBRT files.  These are the files that will serve as the new input to be rendered by the PBRT Docker container.  The Docker container is run from within Matlab and returns its output to a Matlab variable.

### Rendering

The edited recipe is rendered using **piRender**.  The renderer returns Matlab structures that can be used with ISETCam and ISETBio.  This image shows the work flow from a [recent paper](https://openaccess.thecvf.com/content_ICCVW_2019/papers/ADW/Liu_Soft_Prototyping_Camera_Designs_for_Car_Detection_Based_on_a_ICCVW_2019_paper.pdf) that used the system.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/workflow_drivingScene.png" width="500" height="281">
</p>

Over time [the scenes we create](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf) have become increasingly elaborate.  In addition to expanding the set of PBRT scenes we can read, we are also working towards building a database of graphics assets and related resources for experimental testing.
