SUMO methods.

### Building driving scenes 

We assemble driving scenes automatically using Flywheel and iset3d.  We use the scitran toolbox to find assets to download. The iset3d tools set and manipulate the positions of the assets, cameras, lights and the material properties. 

The information specifying the final scene is stored in a render recipe, which is a structure that contains all the parameters needed to render the full scene. This large struct that includes information about the assets, the scene geometry, the camera, and rendering parameters (film resolution, lens properties).  We use the JSONIO tools to read and write the structure.

### Building driving scenes - Flywheel

We describe how we build a scene and store it in Flywheel.  We then describe how to use PBRT to render such a scene.  Finally, we describe how to take the rendered scene data and convert it to a sensor response and an RGB image.

* [t_piDrivingScene_demo.m](https://github.com/ISET/iset3d/blob/master/tutorials/sceneauto/t_piDrivingScene_demo.m) - Illustrates how to assemble a driving scene
* [t_piFlywheelRender](https://github.com/ISET/iset3d/blob/master/tutorials/flywheel/t_piFlywheelRender.m) - Render a scene that has been assembled in Flywheel


### Other scenes

We would really like to have additional means of generating scenes (not automotive).  We are looking at methods for biological models (mouth, in particular).




