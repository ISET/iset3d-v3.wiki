
OVERVIEW HERE




### Building driving scenes 

We assemble driving scenes from assets that have been carefully curated and stored in the Flywheel database.  These include city scenes and various types of objects.  We use the scitran toolbox to find and download assets. We use SUMO (Simulation of Urban Mobility) to position the assets in the driving scene. The iset3d tools are used to edit the positions and many other properties of the assets, cameras, lights and the materials. 

The information specifying the composition of the scene, and that governs how PBRT does the rendering, is stored in a Matlab struct that we call a 'recipe'. In Matlab the recipe is a class (see @recipe).  The information in the recipe is organized as a struct so that we can use JSONIO to read and write its contents in a simple form when communicating with other programs, such as PBRT or storing the information in a readable format in Flywheel.  The JSON file defining the recipe information is large because it includes information about the assets, the scene geometry, the camera, and rendering parameters (film resolution, lens properties).

### Building driving scenes - Flywheel

The links below describe how to build a driving scene in Flywheel, render it with PBRT, and convert it to an ISETCam structure. 

* [Assembling assets into a scene](Flywheel-scene-assembly)
* [Rendering the scene spectral radiance](Flywheel-scene-rendering)
* [Scene spectral radiance to ISETCam objects](Flywheel-isetcam).

### Other scenes

We would like to have additional means of generating scenes (not automotive).  We are looking at methods for biological models (mouth, in particular).




