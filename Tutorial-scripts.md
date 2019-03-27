### Tutorial scripts

These scripts are intended to clarify the key ISET3d functions.

## Pinhole optics scene

[**t_piIntroduction01**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntroduction01.m) - Converts a PBRT teapot scene using pinhole optics, effectively producing an ISETCam scene radiance structure.  If the scene is far away, or largely confined to a narrow plane, then you can use ISETCam optical image methods to convert the scene to an optical image. The ISETCam scene output window is this

![Teapot Scene](https://github.com/RenderToolbox/pbrt2ISET/wiki/images/teapotScene.png)

## Using Remote Toolbox Data 

[**t_piIntroduction02**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntroduction02.m)
This introduction works with a file that is stored in the Remote Data  Toolbox site where we keep various larger PBRT files.  So you must have that repository on your path. This function shows how to download one of the files and render it (25 sec).

The ISETCam scene output window is this
![Chess Set](https://github.com/RenderToolbox/pbrt2ISET/wiki/images/02IntroChessSet.png)

