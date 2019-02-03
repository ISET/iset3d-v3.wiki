## PBRT Scene definition

We are now using PBRT V3 as the default format. 

The minimal input for PBRT-V3 is a scene file.  An example of a PBRT scene file is in **data/V3/teapot/teapot-area-light.pbrt**.  All the information needed for PBRT to render the teapot is included inside that file.

For more typical (and complex) scenes, the scene PBRT file (**sceneName.pbrt**) contains "include" statements that incorporate files from the local sub-directories.  The most common files are named **sceneName_geometry.pbrt** and **sceneName_material.pbrt**. There are also directories that include resources used for the rendering, such as textures and spectral power distributions (spds). Many scenes use **exr** files to define the skymap.

### Controlling scene properties within Matlab (C4D)
Zhenyi, Henryk and Trisha developed a number of functions to control object, material, and skymap properties. These functions use Matlab to parse the critical contents from the text in the scene, geometry or material files. Once the information is loaded into Matlab structures, the user can change the parameters.  The structures are then used to write out new versions of the scene, geometry, material or skymaps.  These files will be the input to the PBRT-V3 docker container.

The Matlab functions are typically used with files that have been exported from a [Cinema 4d](https://www.maxon.net/en-us/products/workflow-integration/file-exchange/) plugin that is provided as part of the PBRT distribution. The output of the C4D plugin is a folder containing these files:

    scene file:     sceneName.pbrt
    geometry file:  sceneName_geometry.pbrt
    materials file: sceneName_material.pbrt

Examples of files created from the plugin are in **data/V3/SimpleScene**. Further, these files can contain 'Include' statements to load files from sub-directories.  

[With help from others](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf), our lab has built up graphics assets and related resources by (a) converting graphics assets from other programs into Cinema4D, (b) making sure the parts are labeled and the units are correct, and then (c) invoking the PBRT plugin to write out the scene, geometry and material files.
