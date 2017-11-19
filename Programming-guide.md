## General approach

The goal of the toolbox is to help people start with a PBRT scene file (V2 now, V3 later) and convert the PBRT scene using our PBRT docker image into either an ISET scene (pinhole optics) or an ISET optical image (including lens model).

We assume this code will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

During the initial development, which will probably extend to the summer of 2018, we will be experimenting with different methods and functions. We hope this toolbox will stabilize by then.

The two main criteria are to (a) provide functionality and (b) write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

## Naming conventions 

### Functions
We try to use "piNounVerb" for functions.  As an example, piCameraCreate, rather than piCreateCamera.  In some cases, we use only "piVerb", such as piRead(fname), piWrite(recipe), piRender(recipe).

### Scripts
Scripts are included mainly to illustrate certain basic operations.  When we find ourselves doing the same thing in many script, we usually turn that action into a function.

### Objects
The critical object for pbrt2ISET is the rendering recipe (see @recipe).  This object contains the information describing how to write out the scene pbrt file that will be rendered.

## Dependencies

### ISET and ISETBIO
We use pbrt2ISET with ISET (for engineers working with cameras) or [ISETBIO](https://github.com/isetbio/isetbio/wiki) (for scientists and engineers working with human vision). ISETBIO is freely available for download.  ISET is available through ImageVal; pricing differs between corporate and university labs. 

### Remote Data Toolbox
The [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) is used to store large data files that are not appropriate for inclusion in the pbrt2ISET github repository.  Most people will only need to use these two functions to download the files we are storing on the cloud.

    piPBRTList;     % Returns the list of current scene names
    piPBRTFetch("sceneName")

### Lightfield Toolbox

Donald Dansereau has written a very useful [Lightfield Toolbox for Matlab](https://github.com/doda42/LFToolbox).  We are organizing our data to take advantage of Donald's work, and we typically clone his repository into the external/ directory.  We suggest that you use Donald's directory rather than the one posted by [Hazirbas](https://github.com/hazirbas).

## Notes about pbrt files

### PBRT Scene files
PBRT-V2 scenes [can be downloaded from this site](http://www.pbrt.org/scenes-v2.html). They are offered as one large 618MB file.

### PBRT Coordinate frames
PBRT is left handed. Z is up.


