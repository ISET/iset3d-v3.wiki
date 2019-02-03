## Scene formats

We are now using PBRT V3 as the default assumption. We have not entirely eliminated V2, but we plan to remove these calls in the near future. 

### General 
The minimal input for PBRT-V3 is a scene file.  An example of a PBRT scene file is in **data/V3/teapot/teapot-area-light.pbrt**.  All the information needed for PBRT to render the teapot is included inside that file.

More commonly, however, scene PBRT file (**sceneName.pbrt**) contains include statements that bring in files in relative sub-directories.  The typical files are sceneName_geometry.pbrt, sceneName_material.pbrt. There may also be directories that include resources that are included in the rendering, such as textures and spectral power distributions (spds). Finally, many scenes use special files to define the skymap; these are often **exr** files.

### More advanced (C4D)
Zhenyi Liu has developed a large number of functions that provide detailed control of the scene object and material properties.  These functions typically read into Matlab the critical contents of the sceneName.pbrt file or the geometry or the material files. The user can then change the properties, manipulating objects and materials within the Matlab code.

These advanced functions are typically applied to sceneName.pbrt files that have been exported from a Cinema 4d (C4D) plugin provided by the PBRT gang.  An example of this type is data/V3/SimpleScene

The output of the plugin is a scene folder for sceneName containing these files:

    scene file:     sceneName.pbrt
    geometry file:  sceneName_geometry.pbrt
    materials file: sceneName_material.pbrt

Each of these files also has an 'Include' statement to bring in files from relative sub-directories.  Many of our scenes use this format.  As a result, we have built up many resources by converting graphics assets from other resources into the Cinema4D file format (.XXX), making sure the parts are labeled and the units are correct, and then invoking the PBRT plugin to write out the scene, geometry and material files.

## Motivation

![San Miguel Scene](https://github.com/isetcam/iset3d/wiki/images/sanmiguelRendering.png)

This is an example of a complex scene, one of many, that you will be able to render using the **iset3d** toolbox. The examples in the wiki explain the logic for scenes like this (s_sanmiguel.m) and others. Each scene has its own details, mainly differing in how they set the rendering parameters, but the core ideas are the same.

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
