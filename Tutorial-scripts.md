These scripts introduce new users to the basic ISET3d functions. They cover very simple topics such as downloading data, changing materials, moving assets, and moving the camera.  More detail is provided in the scripts themselves and in to following pages.

## Pinhole optics scene

[**t_piIntro_start**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_start.m) - Illustrates the basic functions of piRead and piWrite. The model is in the simple PBRT teapot scene, which is rendered using pinhole optics. When a pinhole is used, the output is an ISETCam scene radiance structure. 

The ISETCam scene output window is:

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/teapotScene.png" width="348" height="278">
</p>

## Realistic camera with optics
[**t_piIntro_fisheyelens**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_fisheyelens.m).  Illustrates how to compute the irradiance at the sensor, which we call the optical image. This inserts a 'realistic' camera with a fisheye lens, for a large effect. An array of different lenses are available in the data/lens directory.  Many lens parameters can be set using the recipe.set() commands.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/fisheyelens.png" width="450" height="300">
</p>
