### Tutorial scripts

These scripts are intended to clarify the key ISET3d functions.

## Pinhole optics scene

[**t_piIntro_start**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_start.m) - Converts a PBRT teapot scene using pinhole optics, effectively producing an ISETCam scene radiance structure.  If the scene is far away, or largely confined to a narrow plane, then you can use ISETCam optical image methods to convert the scene to an optical image. The ISETCam scene output window is this

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/teapotScene.png" width="348" height="278">
</p>

## Using Remote Toolbox Data 

[**t_piIntro_rdt**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_rdt.m)
This introduction works with a file that is stored in the Remote Data  Toolbox site where we keep various larger PBRT files.  So you must have that repository on your path. This function shows how to download one of the files and render it (25 sec).

The ISETCam scene output window is this
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/02IntroChessSet.png" width="365" height="264">
</p>

## Using Flywheel

[**t_piIntro_flywheel**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_flywheel.m)

We store many graphics assets in the Flywheel database.  This script shows how to download a file from Flywheel and use it to create an image. Flywheel is used extensively in creating complex driving scenes.  This example also includes glass and other materials that were created for driving scenes.  Read the script to see how to set up the glass material and the number of ray bounces to make the glass appear reasonable.

These are the three ISETCam skymap scenes output by this script
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/03CombinedSkymaps.png" width="929" height="224">
</p>

## Material

## Asset motion
[**t_piIntro_assetmotion**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_assetmotion.m)
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/assetmotion.png" width="771" height="221">
</p>
## Camera motion

