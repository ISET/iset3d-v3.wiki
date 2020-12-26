This is the ISET3d workflow  

* Read a PBRT scene text file into Matlab, 
* The user inspects and edits the scene properties in Matlab, and
* Render the modified scene to produce
  *  scene spectral irradiance at the sensor,
  *  a depth map, 
  *  labels of the materials and objects, or
  *  an illumination map. 

The PBRT scene text files are readable and well-described in the PBRT Book. **ISET3d** enables the user to programmatically control the parameters of the PBRT files within Matlab.

We are vision scientists interested in natural scenes, optics and visual perception. We have a need to specify the physical units of the scenes, optics, and sensors in our vision models. If you have worked with the wonderful artistry of the computer graphics community, you may be aware that their amazing images are designed to be appreciated by the eye, not for quantitative scientists. **ISET3d* helps to bridge that gap by specifying the critical units throughout the rendering calculations.

## Applications
We use **ISET3d** to generate 3D scenes with many objects, textures, surfaces, and lights.  We also experiment with different types of optics, including models of the human eye, multi-element spherical lens, certain types of aspherics, and various types of light field optics.  Our applications range from autonomous driving, medical imaging, and vision science. 

This page briefly adds a little more depth to the three components listed above - the PBRT scene file, the Matlab methods for modifying the scene, and the Docker methods for rendering the scene. The entire Wiki is an explanation of different aspects of these three components. 

We have implemented tutorials showing how to use many of the features of ISET3d, and as system tests. This wiki frequently makes reference to those tutorials. We hope you will try them and ultimately contribute to them.

## PBRT Scene definition

## Background

This [link describing pbrt](https://www.pbrt.org/fileformat-v3.html#overview) is important for understanding the parameters that control PBRT rendering.

PBRT-V3 processing starts with a scene file.  An example of a very simple PBRT scene file is **data/V3/teapot/teapot-area-light.pbrt**.  All the information needed for PBRT to render the teapot is included inside that file.

For more typical (and complex) scenes, the scene PBRT file (**sceneName.pbrt**) contains "Include" statements that incorporate other files. In ISET3d the most common files are named **sceneName_geometry.pbrt** and **sceneName_material.pbrt**. Additional resource files for rendering textures and spectral power distributions are in local directories. Many scenes use **exr** files to define the skymap.

### Controlling scene properties from Matlab
Zhenyi, Trisha and Henryk developed a number of Matlab functions to control object, material, and skymap properties. These parse the contents from the text in the scene, geometry or material files into Matlab structures. The user changes the structure parameters and uses **piWrite** to create new versions of the scene, geometry, material or skymaps.  These modified files are the input to the PBRT-V3 docker container.

The Matlab functions are typically used with files that are exported from a [Cinema 4d](https://www.maxon.net/en-us/products/workflow-integration/file-exchange/) plugin that is part of the PBRT distribution. The output of the C4D plugin is a folder containing these files:

    scene file:     sceneName.pbrt
    geometry file:  sceneName_geometry.pbrt
    materials file: sceneName_material.pbrt

Example files created from the plugin are in **data/V3/SimpleScene**.

[With help from others](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf), our lab built a database of graphics assets and related resources by (a) converting graphics assets from other programs into Cinema4D, (b) making sure the parts are labeled and the units are correct, and then (c) invoking the PBRT plugin to write out the scene, geometry and material files.
