
### Building driving scenes 

We assemble driving scenes from assets that have been carefully curated and stored in the Flywheel database.  These include city scenes and various types of objects.  We use the scitran toolbox to find and download assets. We use SUMO (Simulation of Urban Mobility) to position the assets in the driving scene. The iset3d tools are used to edit the positions and many other properties of the assets, cameras, lights and the materials. 

The information specifying the composition of the scene, and that governs how PBRT does the rendering, is stored in a Matlab struct that we call a 'recipe'. In Matlab the recipe is a class (see @recipe).  The information in the recipe is organized as a struct so that we can use JSONIO to read and write its contents in a simple form when communicating with other programs, such as PBRT or storing the information in a readable format in Flywheel.  The JSON file defining the recipe information is large because it includes information about the assets, the scene geometry, the camera, and rendering parameters (film resolution, lens properties).

### Building driving scenes - Flywheel

We describe how we build a scene and store it in Flywheel.  We then describe how to use PBRT to render such a scene.  Finally, we describe how to take the rendered scene data and convert it to a sensor response and an RGB image.

* [t_piDrivingScene_demo](https://github.com/ISET/iset3d/blob/master/tutorials/sceneauto/t_piDrivingScene_demo.m) - Assembles assets on Flywheel into a driving scene
* [t_piFlywheelRender](https://github.com/ISET/iset3d/blob/master/tutorials/flywheel/t_piFlywheelRender.m) - Renders the assembled scene to spectral radiance, depth, and object labels
* [t_piAcq2IP](https://github.com/ISET/iset3d/blob/master/tutorials/flywheel/t_piAcq2IP.m) - Read the spectral irradiance, depth, and labels into ISETCam OI, and then compute a sensor, and IP

The links below explain in more detail about the steps in
* [Assembling assets into a scene](Flywheel-scene-assembly)
* [Rendering the scene spectral radiance](Flywheel-scene-rendering)
* [Scene spectral radiance to ISETCam objects](Flywheel-isetcam).

### Other scenes

We would like to have additional means of generating scenes (not automotive).  We are looking at methods for biological models (mouth, in particular).




