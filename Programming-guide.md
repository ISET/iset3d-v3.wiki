## General approach

We assume this code will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

The two main criteria are to (a) provide functionality for converting from PBRT scene files to ISET data, and (b) write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  

Please let us know if you have a function we should include, or you have clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

## Naming conventions 

We use 'pi' in many of our function names for the name space (**P**brt2**I**set).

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


