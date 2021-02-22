[Back to Blender create scene](Blender-create-scene)

## Overview
We recommend setting up object materials in pbrt format in Blender. You can export a Blender scene to use in iset3d without setting up pbrt materials, but non-pbrt materials will not be exported. Objects exported without pbrt materials will be given a default gray matte material in iset3d. Our [Blender tutorial](https://github.com/ISET/iset3d/blob/master/tutorials/blender/t_piIntro_Blender.m) in iset3d includes instructions on modifying object materials/textures in iset3d.

## Switch to the pbrt renderer
To set up pbrt materials, first switch the render engine to the pbrt renderer:
* Open the `Render Properties` tab (circled in yellow below).

![](https://i.imgur.com/PYF4dUx.png)

* Open the drop-down menu for `Render Engine` (circled in red above) and select `PBRT_Renderer`.

## Set up the pbrt material of an object
* Left-click the object to select it.
* Click the `Editor Type` button (circled in yellow below) and select `Shader Editor`.

![](https://i.imgur.com/bGKt9GU.png)

* Click the `+New` button (circled in yellow below).

![](https://i.imgur.com/wSKJZYH.png)

* Click on the `Principled BSDF` box (circled in yellow below), then delete it ([del]).

![](https://i.imgur.com/UPWdTia.png)

* Click `Add` (circled in yellow below), then `PBRT -> [the material of your choice]`. A new material box will appear.

![](https://i.imgur.com/iCkrYtF.png)

* Connect this new material box to the `Surface` dot on the `Material Output` box by left-clicking and holding the dot next to the name of your chosen material (circled in yellow below) and dragging a line over to the `Surface` dot (circled in red below).

![](https://i.imgur.com/xFxyIKb.png)

* The two boxes should now be connected (as pictured below).

![](https://i.imgur.com/uXywsec.png)

## Edit the pbrt material of an object
Each pbrt material is different, but can be edited similarly to the example below.
To edit the `Pbrt Matte` box:
* Click on the `Kd` box (circled in yellow below).

![](https://i.imgur.com/2ynDLP4.png)

* Click-and-hold the white circle in the center of the color wheel or at the top of the contrast bar and drag to change the color/contrast of the material.
* Alternatively, edit the RGB, HSV, or Hex values directly.