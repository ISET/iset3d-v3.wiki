Many parameters are set by editing the recipe. The basic idea of how we to set rendering and material parameters is illustrated here.  These examples are from the **t_materials.m** tutorial.

## Setting the surface reflectance

Here is a simple toy scene we use to illustrate various features.  We render it and then show the scene in an ISETCam scene window.

```
thisR = piRecipeDefault('scene name', 'SimpleScene');
piWrite(thisR); 
scene = piRender(thisR);
sceneWindow(scene);
```
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow_simpleScene.png" width="450" height="350">
</p>

The scene has a collection of assets - the figures, the dark plane at the top, the red sphere. The assets and their transformations are stored in the recipe, and we can visualize the tree this way.

thisR.assets.show;

We reference an asset using the get() method.

```
thisAsset = thisR.get('asset','name','Sphere_0');
```

** Image **







<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/teapotScene.png" width="450" height="350">
</p>

## Realistic camera with optics
[**t_piIntro_fisheyelens**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_fisheyelens.m).  Illustrates how to compute the irradiance at the sensor, which we call the optical image. This inserts a 'realistic' camera with a fisheye lens, for a large effect. An array of different lenses are available in the data/lens directory.  Many lens parameters can be set using the recipe.set() commands.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/fisheyelens.png" width="450" height="300">
</p>

thisR = recipe
recipe.set
recipe.get
