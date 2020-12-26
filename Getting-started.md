ISET3D includes a number of tutorial scripts (t_piIntro*) to help users explore the ISET3d functions (iset3d/tutorials/*).  This page briefly describes two of the scripts in the 'Introduction' sub-directory.

## Creating a recipe
The most important ISET3d object is a rendering **recipe**, a Matlab class that has many different methods. To use ISET3d you must understand something about the recipe class.

There are a number of PBRT scenes in the ISET3d GitHub repository within the data/V3 directory. The tutorial [**t_piIntro_start**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_start.m) begins with the function piRecipeDefault which reads in a particularly simple scene, the sphere.

```
>> thisR = piRecipeDefault('scene name','sphere');
Read 1 materials
Reading C4D geometry information.
>> 
```
The variable **thisR** is an instance of the recipe class.  It contains a combination of data and rendering parameters that will be passed to the Docker container that renders the scene.  

```
>> thisR

thisR = 

  recipe with properties:

            camera: [1×1 struct]
           sampler: [1×1 struct]
              film: [1×1 struct]
            filter: [0×0 struct]
        integrator: [1×1 struct]
          renderer: []
            lookAt: [1×1 struct]
             scale: []
             world: {5×1 cell}
            lights: {1×0 cell}
    transformTimes: [0×0 struct]
         inputFile: '/Users/wandell/Documents/MATLAB/iset3d/data/V3/sphere/sphere.pbrt'
        outputFile: '/Users/wandell/Documents/MATLAB/iset3d/local/sphere/sphere.pbrt'
      renderedFile: ''
           version: 3
         materials: [1×1 struct]
          textures: [1×1 struct]
            assets: [1×1 tree]
          exporter: 'C4D'
             media: []
          metadata: []
         recipeVer: 2

>> 
```







<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/teapotScene.png" width="450" height="350">
</p>

## Realistic camera with optics
[**t_piIntro_fisheyelens**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_fisheyelens.m).  Illustrates how to compute the irradiance at the sensor, which we call the optical image. This inserts a 'realistic' camera with a fisheye lens, for a large effect. An array of different lenses are available in the data/lens directory.  Many lens parameters can be set using the recipe.set() commands.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/fisheyelens.png" width="450" height="300">
</p>
