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

## Motivation

![San Miguel Scene](https://github.com/isetcam/iset3d/wiki/images/sanmiguelRendering.png)

This is an example of a complex scene (from PBRT-V2, actually), one of many, that you will be able to render using the **iset3d** toolbox. The examples in the wiki explain the logic for scenes like this (s_sanmiguel.m) and others. Each scene has its own details, mainly differing in how they set the rendering parameters, but the core ideas are the same.

In this section we use the small teapot-area-light data from **iset3d/data/teapot-area**.  This is the simplest logic, based on PBRT Version 2. In the next few months we will replace even these introductory examples with the new Version 3 examples that we have implemented.  We describe more about the Version 3 implementation as we get into the weeds, later in the wiki.

### Initializing the compute environment

We begin by initializing ISETCAM and configuring the Docker environment. This initialization needs to be run once for any Matlab session.

```
%% Set up ISET and Docker
ieInit;      % isetcam initialization
if ~piDockerExists, piDockerConfig; end   % Check that docker is configured 
```

### The PBRT scene file and data

Next, read the scene PBRT file. 

The piRead() function expects that the PBRT scene and its related files are in a directory that has a main scene file (<fname>.pbrt). This file includes auxiliary files stored in local sub-directories (geometry, brdfs, textures, spds). Some simple examples are in the directory fullfile(piRootPath,'data','teapot-area').  As we move to Version 3, we formalized the names, formats and methods for modifying these files from Matlab functions.   

### Reading the scene

We read the PBRT scene and create a rendering recipe. A recipe is an iset3d class that includes the parameters needed to call PBRT.  The returned recipe here is thisR.

    thisR = piRead(pbrtSceneInput) 

The piRead function analyzes the contents of the pbrt scene file to initialize the recipe. In addition to reading the main PBRT scene file, we have methods for reading and modifying the geometry and material information.  These will be described elsewhere.

### Editing the scene properties

To achieve a specific rendering, you edit the rendering recipe parameters. 

     thisR.set(parameter,value) 

Various scene properties can be modified in the recipe (e.g., textures, object distances, material properties, optics properties).  Also, you can set the field of view, the spatial resolution of the output image, lens properties, the spectrum, position, and type, and so forth. As we understand more about PBRT, we add more functionality to the editing.

### Saving the modified scene 

After modifying the recipe, you write out a new version of the scene pbrt files in the **working directory**.  The location of this directory is set as part of the recipe.  

    piWrite(thisR)

The piWrite function saves the modified scene PBRT file, and it also copies auxiliary files to the working directory. For example, it copies any necessary lens file, SPDs and such. (The original lens files are stored in data/lens directory).

The modified scene files that are written out in the working directory. The working directory will be mounted by the docker container, and the files in that directory are used to create the rendered image.

### Rendering the ISET structure
    
Finally, invoke the PBRT docker container to render and return an ISETCAM/ISETBIO structure. If the optics are pinhole, an ISETCAM/ISETBIO scene is returned; if the optics include a lens or light field, an ISETCAM/ISETBIO optical image is returned.

    ieObject = piRender(thisR)
