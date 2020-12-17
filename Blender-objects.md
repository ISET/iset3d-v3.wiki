[Back to Create Blender scene](Create-Blender-scene)

## Overview
If you already have a completed Blender scene, you can skip these instructions (though, we recommend checking out the section below on **Naming your objects**). The instructions below will walk through some basics of creating the geometry of objects in Blender. These are general Blender instructions (not specific to the use of the Blender-to-pbrt exporter), as the exporter does not require any special modifications to object geometry.

## The default Blender scene
If you are working with a new Blender scene, the default scene will come with a cube object (circled in red below) and a light (circled in yellow below). Unless you want to use the cube in your scene, you can delete it (left-click on the cube, then click [del]). The light can also be deleted. See the **Lights** section below for more on lights.

![](https://i.imgur.com/atM0b4o.png)

## Creating an object
To create a new object in your Blender scene:
* Click `Add -> Mesh -> [your object of choice]` (as pictured below).

![](https://i.imgur.com/pD74yt2.png)

## Naming your objects
You will need to know the name of an object to edit it in iset3d, so we recommend giving your objects unique names in Blender*. Our [Blender tutorial](https://github.com/ISET/iset3d/blob/blender/tutorials/blender/t_piIntro_Blender.m) in iset3d will list the names of the objects in your scene, but you will need to know what name goes with what object.

You may also find it helpful to use the same string in the names of all related objects. For example, if you create a robot in your scene, you may want to name its parts "RobotTorso" and "RobotLeftArm". You will then be able to easily modify all related objects in iset3d by, for example, modifying all objects with names that contain the string "Robot".

*

There is one exception: plane objects will not be matched to their names in iset3d. Planes will be given arbitrary names ('Object#n').

To change the name of an object:
* Right-click the name of the object under `Scene Collection` (circled in yellow below).
* Click `ID Data -> Rename`, then type in the new name.

![](https://i.imgur.com/KP8SKT5.png)

## Moving your objects
* Select an object (left-click on the object).
* Click the `Move` button (circled in yellow below), then click a directional arrow and drag to move in that direction.
* Alternatively, click [n] to open the `Transform` menu (circled in red below), and edit the `Location` of the object by clicking on the X, Y, or Z location to edit it.

## Scaling your objects
* Click [s], then move the mouse cursor outwards or inwards to scale, then left-click to set the scale.
* Alternatively, click [n] to open the `Transform` menu (circled in red above), and edit the `Rotation` of the object by cliking on the X, Y, or Z rotation to edit it.

## Adding objects from other Blender scenes
You may want to copy in objects from other Blender scenes (such as scenes downloaded from 3D scene libraries) into your Blender scene. To do so:
* You can open the other scene in Blender, left-click to select an object, click [ctrl]+[c] to copy the object, and then click [ctrl]+[v] in your scene to copy the object into your scene.
* Alternatively, if you may want to work with two instances of Blender at the same time to copy over multiple objects from the other Blender scene into your scene. To open a 2nd instance of Blender:
  * Right-click the Blender application icon.
  * Click `Show Package Contents -> Contents -> Mac OS -> Blender`. 

## Lights
When you open Blender, the default Blender scene contains a light. This light will not be exported by the Blender-to-pbrt exporter, and you can delete it if you'd like. 
<<<<< Notes on adding light objects >>>>>