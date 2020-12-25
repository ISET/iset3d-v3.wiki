## PBRT Scene definition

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
