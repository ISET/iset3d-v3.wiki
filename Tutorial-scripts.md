These scripts introduce new users to the basic ISET3d functions. They cover very simple topics such as downloading data, changing materials, moving assets, and moving the camera.  More detail is provided in the scripts themselves and in to following pages.

## Pinhole optics scene

[**t_piIntro_start**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_start.m) - Illustrates the basic functions of piRead and piWrite. The model is in the simple PBRT teapot scene, which is rendered using pinhole optics. When a pinhole is used, the output is an ISETCam scene radiance structure. 

The ISETCam scene output window is:

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/teapotScene.png" width="348" height="278">
</p>

## Using Remote Toolbox Data 

[**t_piIntro_rdt**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_rdt.m)
We store a number of larger PBRT scenes in the cloud.  We retrieve these using the Remote Data Toolbox. This script illustrates how to download one of the files and render it (25 sec).

The ISETCam scene window is:
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/02IntroChessSet.png" width="365" height="264">
</p>

## Using Flywheel
[**t_piIntro_flywheel**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_flywheel.m). We store many graphics assets for automotive scenes in a [Flywheel.io](https://flywheel.io) database. By randomly sampling from the assets, we create a large variety of scenes. This script downloads files from Flywheel to create an image. 

The three ISETCam skymap scenes, without the labels, that will appear in the sceneWindow are:
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/03CombinedSkymaps.png" width="929" height="224">
</p>

## Material
[**t_piIntro_material**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_material.m). To creaet a variety of scenes for machine-learning, we program changes in object positions and material properties. The SimpleScene example changes an object from a general material (uber) to glass and then to mirror. To render glass and mirror it is important to increase the number of ray bounces, and this is illustrated as well. 

The three ISETCam material scenes, without the labels, that will appear in the sceneWindow are:
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/04Material.png" width="914" height="230">
</p>

## Asset motion
[**t_piIntro_assetmotion**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_assetmotion.m).  Individual assets can be assigned a translation or rotation during the simulated 'exposure' opening. In this case, the rays are scattered from the object in several different positions.  This illustrates how to set up the motion parameters.

The two ISETCam asset motion scenes, without the labels, that will appear in the sceneWindow are:
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/motionasset.png" width="771" height="221">
</p>

## Camera motion
[**t_piIntro_cameramotion**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_cameramotion.m). The camera can be assigned a translation or rotation during the simulated 'exposure' opening. This script shows how to set up the camera translation and rotation parameters.

The three ISETCam camera motion scenes, without the labels, that will appear in the sceneWindow are:
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/motioncamera.png" width="992" height="247">
</p>