## Motivation

The Matlab script **s_sanmiguel.m** is an example of a complex scene you will be able to render.  But do not try it just yet; it is large, so you shouldn't learn using it.

![San Miguel Scene](https://github.com/isetcam/iset3d/wiki/images/sanmiguelRendering.png)

The example scripts in this section follow the same logic as **s_sanmiguel.m**, differing in how they set the rendering parameters.  Also, they use the relatively small teapot-area-light data from **pbrt2ISET/data/teapot-area**.

(These are all Version 2 examples.  Soon, we will be replacing them with Version 3 examples using our new methods.)

### Initializing the compute environment

All of the examples begin by initializing ISET and configuring the Docker environment. This only needs to be run once for any Matlab session.

```
%% Set up ISET and Docker
ieInit;
if ~piDockerExists, piDockerConfig; end
```

### The PBRT scene file and data

Next, the examples all read the scene PBRT file. 

The piRead() function expects that the PBRT scene and its related files are curated into a directory that has a main scene file (<fname>.pbrt).  Typically this file points to auxiliary files stored in local sub-directories (geometry, brdfs, textures, spds). Some simple examples are in the directory fullfile(piRootPath,'data','teapot-area').

### Reading the scene

We read the PBRT scene and return a rendering recipe, thisR. 

    thisR = piRead(pbrtSceneInput) 

The piRead function analyzes the contents of the pbrt scene file and creates a rendering recipe. In addition to reading the main PBRT scene file, we have methods for reading and modifying geometry and material information.  These are described elsewhere.

### Editing the scene properties
Next, we edit the rendering recipe parameters.

     thisR.set(parameter,value) 

After modifying the parameters, we write out a new version of the scene pbrt files.  These modified files are used by the docker container. This **working directory** should always be set here.  Various scene properties can be modified (e.g., textures, object distances, material properties, optics properties).  We explain how to do that elsewhere.

### Saving the modified scene 

Next, write out an edited version of the file to the **working directory**. 

    piWrite(thisR)

The files in the working directory will be mounted and rendered by the docker container. 

The piWrite function saves the modified scene PBRT file, and it also copies auxiliary files to the working directory. For example, it copies any necessary lens file, SPDs and such. (The original lens files are stored in data/lens directory).

### Rendering the ISET structure
    
Finally, invoke the docker container to render and return an ISET structure. If the optics are pinhole, a ISET scene will be returned; if the optics include a lens or light field, an ISET optical image will be returned.

    ieObject = piRender(thisR)
