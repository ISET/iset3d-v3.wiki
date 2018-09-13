## Motivation

![San Miguel Scene](https://github.com/isetcam/iset3d/wiki/images/sanmiguelRendering.png)

This is an example of a complex scene, one of many, that you will be able to render using the toolbox. The examples in this section of the wiki explain the simple logic for this scene (s_sanmiguel.m).  Each scene has its own details, mainly differing in how they set the rendering parameters.  But the core ideas are the same.

In this section we use the small teapot-area-light data from **iset3d/data/teapot-area**.  This is the simplest logic, based on PBRT Version 2. We are now using Version 3, however, and in the next few months we will replace these examples with the new methods.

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

To achieve a specific rendering, you edit the rendering recipe parameters.  You can set the field of view, the spatial resolution, the lens properties, adjust the lighting, and so forth.  

     thisR.set(parameter,value) 

Various scene properties can be modified (e.g., textures, object distances, material properties, optics properties). 

### Saving the modified scene 

After modifying the recipe, you write out a new version of the scene pbrt files.  These modified files are used by the docker container. This **working directory** should always be set here.   We explain how to do that elsewhere.

Next, write out an edited version of the file to the **working directory**. 

    piWrite(thisR)

The files in the working directory will be mounted and rendered by the docker container. 

The piWrite function saves the modified scene PBRT file, and it also copies auxiliary files to the working directory. For example, it copies any necessary lens file, SPDs and such. (The original lens files are stored in data/lens directory).

### Rendering the ISET structure
    
Finally, invoke the docker container to render and return an ISET structure. If the optics are pinhole, a ISET scene will be returned; if the optics include a lens or light field, an ISET optical image will be returned.

    ieObject = piRender(thisR)
