## General approach

The goal of the toolbox is to help people start with a PBRT scene file (V2 now, V3 later) and convert the PBRT scene using our PBRT docker image into either an ISET scene (pinhole optics) or an ISET optical image (including lens model).

We assume this code will be used as a toolbox (library) that is on the user's path; the user's project will be in a separate repository. 

During the initial development, which will probably extend to the summer of 2018, we will be experimenting with different methods and functions. We hope this toolbox will stabilize by then.

The two main criteria are to (a) provide functionality and (b) write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

## Naming conventions 

### Functions
We try to use "piNounVerb" for functions.  As an example, piCameraCreate, rather than piCreateCamera.  In some cases, we use only "piVerb", such as piRead(fname), piWrite(recipe), piRender(recipe).

### Scripts
Scripts are included mainly to illustrate certain basic operations.  When we find ourselves doing the same thing in many script, we usually turn that action into a function.

### Objects
The critical object for pbrt2ISET is the rendering recipe (see @recipe).  This object contains the information describing how to write out the scene pbrt file that will be rendered.

## Repository dependencies
We plan to use pbrt2ISET with ISET (for people working with camera) or [ISETBIO](https://github.com/isetbio/isetbio/wiki) (for people working with human vision). ISETBIO is freely available for download.  ISET is available through ImageVal; its pricing differs between corporate and university labs. 

The [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) is used to store large data files that are useful but not appropriate for the github repository.  Most people will only need to use these two functions to download the files we are storing on the cloud.

    piPBRTList;     % Returns the list of current scene names
    piPBRTFetch("sceneName")

## Notes about pbrt files

### PBRT Coordinate frames
PBRT is left handed. Z is up.

### PBRT Scene files
PBRT-V2 scenes [can be downloaded from this site](http://www.pbrt.org/scenes-v2.html). They are offered as one large 618MB file.

### Programming TODO 

When a file has an 'Include' in it, we need to copy the reference over to the location of the render.
Get the specification for the format in the .pbrt files that Trisha needs.  I think it is mainly a blank line after each block and four spaces before the parameter/value lists.

## Important functions

    recipe.set and recipe.get

```
%    thisRecipe = piRead(fname, ...)
%
% This function parses the scene pbrt file and returns critical
% rendering information in the "recipe". This struct contains all the
% essential information on how to render the given scene. We can
% modify the recipe programmatically to generate multiple renderings. 

%     piWrite(recipe,'overwritefile',true/false,'overwritedir',true/false)
%
% The function piWrite uses the recipe to write out a PBRT file that
% can be used to implement the specifics of the recipe.  The function
% piRender uses the PBRT scene file and the recipe to execute the PBRT
% docker image and produce the rendered output (in an ISET scene or oi
% format).

%
piCameraCreate - Makes different types of camera lens objects
    realistic, pinhole, lightfield

%
piDockerConfig

%
piRender - Runs the docker container

```

