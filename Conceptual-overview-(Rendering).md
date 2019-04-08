## PBRT Scene definition

The minimal input for PBRT-V3 is a scene file.  An example of a PBRT scene file is in **data/V3/teapot/teapot-area-light.pbrt**.  All the information needed for PBRT to render the teapot is included inside that file.

For more typical (and complex) scenes, the scene PBRT file (**sceneName.pbrt**) contains "include" statements that incorporate other files. In ISET3d the most common files are named **sceneName_geometry.pbrt** and **sceneName_material.pbrt**. Additional resource files for rendering textures and spectral power distributions are in local directories. Many scenes use **exr** files to define the skymap.

### Controlling scene properties within Matlab
Zhenyi, Trisha and Henryk developed a number of Matlab functions to control object, material, and skymap properties. These parse the contents from the text in the scene, geometry or material files into Matlab structures. The user changes the structure parameters and uses **piWrite** to create new versions of the scene, geometry, material or skymaps.  These modified files are the input to the PBRT-V3 docker container.

The Matlab functions are typically used with files that have been exported from a [Cinema 4d](https://www.maxon.net/en-us/products/workflow-integration/file-exchange/) plugin that is part of the PBRT distribution. The output of the C4D plugin is a folder containing these files:

    scene file:     sceneName.pbrt
    geometry file:  sceneName_geometry.pbrt
    materials file: sceneName_material.pbrt

Examples of files created from the plugin are in **data/V3/SimpleScene**.

[With help from others](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf), our lab has built up graphics assets and related resources by (a) converting graphics assets from other programs into Cinema4D, (b) making sure the parts are labeled and the units are correct, and then (c) invoking the PBRT plugin to write out the scene, geometry and material files.
