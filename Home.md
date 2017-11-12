
The **pbrt2ISET** repository is renders PBRT files into ISET scenes and optical images. The goal here is to create a simpler subset of RenderToolbox4 to speed up our processing experiments.  

The functions in **pbrt2ISET** read the PBRT scene file, parsing its contents into an object that defines the critical elements of the PBRT scene file (**piRead**).  This function returns an object we call a 'recipe'. The user can set the recipe object properties to adjust how the scene will be rendered. The data are written (**piWrite**) to a directory, and the pbrt-v2-spectral docker image is invoked (**piRender**).

### Conceptual overview

The basic processing begins by initializing the Docker and ISET systems.  This only needs to be run once for any Matlab session.

```
%% Set up ISET and Docker
ieInit;
if ~piDockerExists, piDockerConfig; end
```

We expect that the PBRT scene and its related files are curated into a directory three has a main scene file (<fname>.pbrt) and several directories (geometry, brdfs, textures, spds). These directories contain necessary auxiliary data for the PBRT rendering. Some simple examples are contained in the directory data, such as in the directory teapot-area.  

Then, we read the PBRT scene and return a rendering recipe, thisR. 

    thisR = piRead(pbrtSceneInput) 

The piRead function analyzes the contents of the pbrt scene file and creates a rendering recipe. Only the contents outside of the World block are analyzed.

Next, we edit the rendering recipe parameters.

     thisR.set(parameter,value) 

The output location where the modified file will be saved for running the docker container should always be set here.

Next, use 

    piWrite(thisR)

to save out an edited version of the file. In addition to editing the scene PBRT file, piWrite copies the auxiliary information in the pbrt scene directory to the working directory that will be mounted by the docker image. It also copies the lens file, if needed.  Our lens files are stored in data/lens directory.
    
Finally, invoke the docker image to render the image and return an ISET structure. If the optics are pinhole, then a scene structure will be returned;  if the optics are lens or light field, then an optical image will be returned.

    ieObject = piRender(thisR)

## Notes

### Relationship to RenderToolbox4

The RenderToolbox4 has much more generality, starting with its ability to use OBJ and MTL files.  These can be imported using the mexximp tools, and the parameters modified and through a range of values to create Conditions files and Mapping files.  These are written out to produce a sequence of PBRT or Mitsuba renderings.  That process is much more complicated and requires deeper understanding than this pbrt2ISET toolbox.

The simplifications are that we (a) begin with PBRT-V2 scene files, and (b) don't concern ourselves with the Conditions and Mappings, and (c) only use PBRT. 

We do plan to use RenderToolbox4 to produce PBRT example data sets that can be used here.

### PBRT V3

We plan to move to PBRT V3, but this will take a couple of months.

### Cloud computing

We are creating tools to do this processing in Alibaba-Cloud and Google-Cloud. That work is underway in the cloud branch of the RenderToolbox4 repository.  It will be extracted from there into a separate repository.



