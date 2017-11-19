
We use the **pbrt2ISET** repository to render PBRT files into ISET (or ISETBIO) scenes and optical images. 

The functions in **pbrt2ISET** read a PBRT scene file, parse its contents into a 'recipe' object that defines the critical elements of the PBRT scene file (**piRead**).  The user adjusts the recipe properties to set how the scene will be rendered. The adjusted scene pbrt file is saved to a directory (**piWrite**) that the docker image (vistalab/pbrt-v2-spectral)  mounts to render (**piRender**).

The goal of the toolbox is to help people start with a PBRT scene file (V2 now, V3 later) and convert the PBRT scene using our PBRT docker image into either an ISET scene (pinhole optics) or an ISET optical image (including lens model).

We assume this code will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

During the initial development, which will probably extend to the summer of 2018, we will be experimenting with different methods and functions. We hope this toolbox will stabilize by then.

The two main criteria are to (a) provide functionality and (b) write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

The paragraphs below are a conceptual overview.  More detailed examples are in the [Local data examples](Local-data-examples) page.

## Overview

### Initializing the compute environment

The basic processing begins by initializing the Docker and ISET systems.  This only needs to be run once for any Matlab session.

```
%% Set up ISET and Docker
ieInit;
if ~piDockerExists, piDockerConfig; end
```

### The PBRT scene file and data

We expect that the PBRT scene and its related files are curated into a directory three has a main scene file (<fname>.pbrt).  Typically this file include auxiliary files stored in local sub-directories (geometry, brdfs, textures, spds). Some simple examples are contained in the directory data, such as in the directory teapot-area, and a relatively complex example of the sanmiguel scene is available on the [Cloud data examples](Cloud-data-examples).

### Reading the scene

We read the PBRT scene and return a rendering recipe, thisR. 

    thisR = piRead(pbrtSceneInput) 

The piRead function analyzes the contents of the pbrt scene file and creates a rendering recipe. Only the contents outside of the World block are analyzed.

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



