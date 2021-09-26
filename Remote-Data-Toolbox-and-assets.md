### Remote Data Toolbox (optional)

(We are starting to move more towards Flywheel.)

> _The methods still work, but we may have a simpler solution relying on the Stanford Cardinal online resources.  See the the ISETCam function ieWebGet() for what we think will be the future method (DJC/BW)._

The [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) is used to store large data files that are not appropriate for inclusion in the ISET3d or ISETCam github repositories. Most people will only need to use these two functions to download files stored on the cloud. 

    piPBRTList;     % Returns the list of current scene names
    piPBRTFetch("sceneName")

We appear to be phasing out our use of this toolbox because it is somewhat brittle and complex to use.  The Remote Data Toolbox requires Java JDK/JRE to be installed. The most recent version does not seem to work with the version of Gradle used with the toolbox. If you run into gradle errors, try uninstalling your current version of JDK/JRE and install [version 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).  

## Historical notes (RenderToolbox)

The RenderToolbox4 started with the ability to use OBJ and MTL files.  These can be imported using the mexximp tools, and the parameters modified and through a range of values to create Conditions files and Mapping files.  These are written out to produce a sequence of PBRT or Mitsuba renderings.  That process is much more complicated and requires deeper understanding than this pbrt2ISET toolbox.

ISET3d started with some simplifications; we (a) begin with PBRT-V2 scene files, and (b) don't concern ourselves with the Conditions and Mappings, and (c) only use PBRT. 

Like RenderToolbox4 we are converting Blender data into PBRT data sets.

