* We assume **iset3d** and **isetcam** will be used as a toolboxes (library) on the user's path. The user's project will be in a separate repository. 
* **iset3d* is designed to (a) provide functionality for converting from PBRT scene files to ISET data, and (b) write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.
* The coding conventions follow the [isetcam](https://github.com/isetcam/isetcam/wiki/Programming) conventions.

## Naming conventions 

We use 'pi' to as the name space because the functionality convert **P**BRT to **I**SET. 

### Functions
We try to use "piNounVerb" for functions.  As an example, piCameraCreate, rather than piCreateCamera.  In some cases, we use only "piVerb", such as piRead(fname), piWrite(recipe), piRender(recipe).

### Scripts
Scripts are typically denoted by s_<mainName>. These are included to illustrate basic operations.  When we find ourselves doing the same thing in many scripts, we turn that action into a function.

### Objects
The critical object for pbrt2ISET is the rendering recipe (see @recipe).  This object contains the information describing how to write out the scene pbrt file that will be rendered.  We are also planning on importing a @lens and related objects from CISET.

## Notes about pbrt files

### PBRT Scene files
PBRT-V2 scenes [can be downloaded from this site](http://www.pbrt.org/scenes-v2.html). They are offered as one large 618MB file.

### PBRT Coordinate frames
PBRT is left handed. Z is up.


