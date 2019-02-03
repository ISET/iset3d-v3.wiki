## Scene formats

We are now using the docker image that contains PBRT V3 as the default. The minimal input for PBRT-V3 is a scene file.  An example of a PBRT scene file is in **data/V3/teapot/teapot-area-light.pbrt**.  All the information needed for PBRT to render the teapot is included inside that file.

For the typical scenes, the scene PBRT file (**sceneName.pbrt**) contains "include" statements that incorporate files from the local sub-directories.  The most common files are named **sceneName_geometry.pbrt** and **sceneName_material.pbrt**. There are also directories that include resources used for the rendering, such as textures and spectral power distributions (spds). Many scenes use **exr** files to define the skymap.

### Controlling properties within Matlab (C4D)
Zhenyi Liu developed a number of functions to control object, material, and skymap properties. These functions read Matlab the critical contents of the scene, geometry or material files. After they are read in, the user can change the specifications and write out new versions of the file within the Matlab code.

These functions are typically applied to files that have been exported from a [Cinema 4d, C4D](https://www.maxon.net/en-us/products/workflow-integration/file-exchange/) plugin provided by the PBRT developers.  An example of a file created this way is in **data/V3/SimpleScene**

The output of the C4D plugin is a folder containing these files:

    scene file:     sceneName.pbrt
    geometry file:  sceneName_geometry.pbrt
    materials file: sceneName_material.pbrt

Each of these files also has an 'Include' statement to bring in files from relative sub-directories.  Many of our scenes use this format.  As a result, we have built up resources by (a) converting graphics assets from other programs into Cinema4D, (b) making sure the parts are labeled and the units are correct, and then (c) invoking the PBRT plugin to write out the scene, geometry and material files.
