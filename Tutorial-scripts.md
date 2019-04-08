### Tutorial scripts

These scripts are intended to clarify the key ISET3d functions.

## Pinhole optics scene

[**t_piIntro_start**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_start.m) - Illustrates the basic functions of piRead and piWrite. The model is in the simple PBRT teapot scene, which is rendered using pinhole optics. 
When a pinhole is used, the output is an ISETCam scene radiance structure. The ISETCam scene output window is this

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/teapotScene.png" width="348" height="278">
</p>

## Using Remote Toolbox Data 

[**t_piIntro_rdt**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_rdt.m)
We store a number of larger PBRT scenes in the cloud.  We retrieve these using the Remote Data Toolbox. This script illustrates how to download one of the files and render it (25 sec).

The ISETCam scene output window is this
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/02IntroChessSet.png" width="365" height="264">
</p>

## Using Flywheel

[**t_piIntro_flywheel**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_flywheel.m). We store many graphics assets for automotive scenes in a [Flywheel.io](https://flywheel.io) database. By randomly sampling from the assets, we create a large variety of scenes. This script downloads files from Flywheel to create an image. 

These are the three ISETCam skymap scenes output by this script
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/03CombinedSkymaps.png" width="929" height="224">
</p>

## Material

[**t_piIntro_material**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_material.m). To creaet a variety of scenes for machine-learning, we program changes in object positions and material properties,  example also includes glass and other materials that were created for driving scenes.  Read the script to see how to set up the glass material and the number of ray bounces to make the glass appear reasonable.

Images - Not yet implemented
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/03CombinedSkymaps.png" width="929" height="224">
</p>

## Asset motion
[**t_piIntro_assetmotion**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_assetmotion.m)
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/assetmotion.png" width="771" height="221">
</p>

## Camera motion
[**t_piIntro_assetmotion**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_cameramotion.m)

Not yet implemented.
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/assetmotion.png" width="771" height="221">
</p>