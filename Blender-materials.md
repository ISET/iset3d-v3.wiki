[Back to Create Blender scene](Create-Blender-scene)

## Overview
We recommend setting up object materials in pbrt format in Blender. You can export a Blender scene to use in iset3d without setting up pbrt materials, but non-pbrt materials will not be exported. Our [Blender tutorial](https://github.com/ISET/iset3d/blob/blender/tutorials/blender/t_piIntro_Blender.m) in iset3d includes additional instructions on modifying object materials/textures in iset3d (instructions for adding materials to an object exported without a material are pending).

## Set up the pbrt material of an object
* Left-click the object to select it.
* Click the `Editor Type` button (circled in yellow below) and select `Shader Editor`.
* Click the `+New` button (circled in red above).
* Click on the `Principled BSDF` box (circled in yellow below), then delete it ([del]).
* Click `Add` (circled in red above), then `PBRT -> [the material of your choice]`. A new material box will appear.
* Connect this new material box to `Surface` on the `Material Output` box (as circled in yellow below), by left-clicking and holding the circle next to the name of your material and draggin a line over to the `Surface` circle.

## Edit the pbrt material of an object
* To edit the color of a material....