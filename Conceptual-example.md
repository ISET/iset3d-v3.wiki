## Motivation

The script **s_sanmiguel** is an example of the kind of scene you should be able to render.  But do not try it just yet.

![San Miguel Scene](https://github.com/isetcam/iset3d/wiki/images/sanmiguelRendering.png)

The sanmiguel scene is large, so you shouldn't start with it. Because of its size, we place it on a Cloud site that can be accessed using the function **piFetchPBRT**.  Access to these files is explained in the [Cloud data](Cloud-data) page.

The example scripts in this section follow the same logic as **s_sanmiguel.m**.  They differ in how they set the rendering parameters.  Also, they use the relatively small teapot-area-light data from **pbrt2ISET/data/teapot-area**.

### Initializing the compute environment

All of the examples begin by initializing ISET and configuring the Docker environment. This only needs to be run once for any Matlab session.

```
%% Set up ISET and Docker
ieInit;
if ~piDockerExists, piDockerConfig; end
```

### The PBRT scene file and data

Next, the examples all read the scene PBRT file. 

The piRead() function expects that the PBRT scene and its related files are curated into a directory that has a main scene file (<fname>.pbrt).  Typically this file points to auxiliary files stored in local sub-directories (geometry, brdfs, textures, spds). Some simple examples are contained in the directory data, such as in the directory teapot-area, and a relatively complex example of the sanmiguel scene is available on the [Cloud data examples](Cloud-data-examples).

### Reading the scene

We read the PBRT scene and return a rendering recipe, thisR. 

    thisR = piRead(pbrtSceneInput) 

The piRead function analyzes the contents of the pbrt scene file and creates a rendering recipe. Only the file contents outside of the World block are analyzed.

### Editing the scene properties
Next, we edit the rendering recipe parameters.

     thisR.set(parameter,value) 

The output location where the modified file will be saved for running the docker container should always be set here.

### Saving the scene to the working directory

Next, use 

    piWrite(thisR)

to save out an edited version of the file. In addition to editing the scene PBRT file, piWrite copies the auxiliary information in the pbrt scene directory to the working directory that will be mounted by the docker image. It also copies the lens file, if needed.  Our lens files are stored in data/lens directory.

### Rendering the ISET structure
    
Finally, invoke the docker image to render the image and return an ISET structure. If the optics are pinhole, then a scene structure will be returned;  if the optics are lens or light field, then an optical image will be returned.

    ieObject = piRender(thisR)
