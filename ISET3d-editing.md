* **t_materials.m**


[Detail here for later.](Read-Write-functions)

Many parameters are set by editing the recipe. The basic idea of how we to set rendering and material parameters is illustrated here.  These examples are from the **t_materials.m** tutorial.

## Assets

Here is a toy scene we use to illustrate editing. We read and render it first without any edits. 

```
thisR = piRecipeDefault('scene name', 'SimpleScene');
piWrite(thisR); 
scene = piRender(thisR);  % The render returns a scene because the optics are a pinhole
sceneWindow(scene);       % This is an ISETCam window
```
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow_simpleScene.png" width="450" height="350">
</p>

The scene has a collection of assets - the figures, the dark plane at the top, the red sphere. The assets and their transformations are stored in the recipe, and we can visualize the asset tree this way.

    thisR.assets.show;

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow_simpleSceneAssets.png" width="650" height="200">
</p>

We reference a specific asset using the get() method.

```
>> thisR.get('asset','Sphere_O')
ans = 
  struct with fields:
               type: 'object'
               name: '019ID_Sphere_O'
    mediumInterface: []
           material: [1×1 struct]
              shape: [1×1 struct]
```
The sphere object has a unique name, a material specification and a shape.  If you look at the asset tree, you will see nodes above the Sphere object. These branches of the tree contain information about position, scale, and rotation of everything that is below the node. 

A simple set() command can change the position of an asset.  In this case, we translate the sphere to the left and forward.  And we rotate the blue figure 3m away (figure_3m_O) around the z axis.

```
thisR.set('asset','Sphere_O','translate',[-2 0 2]);
thisR.set('asset','figure_3m_O','rotate',[0 0 30]);
piWrite(thisR); scene = piRender(thisR); sceneWindow(scene);
```

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow_simpleSceneTR.png" width="450" height="350">
</p>

Recipes have methods for editing the tree branches in many ways, including chopping and grafting on branches.

## Materials
Each of the leaves of the tree represents an object.  The leaves have material and shapes encoded. The blue stick figure has a blue material, and we can change the color with a set.  First, we find the blue figure's material, and then we set it to a shade of green.
```
>> matName = thisR.get('asset','figure_3m_O','material name')
matName =
    'uber_blue'
>> thisR.set('material', matName, 'kd value', [0 0.5 0]);
```
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow_simpleSceneGreen.png" width="450" height="350">
</p>

There are many color properties of a material, and there are many types of materials (including glass, mirrors, matte and so forth).  You can specify material properties with RGB values or with full spectral functions.

## Optics
[**t_piIntro_fisheyelens**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_fisheyelens.m).  Illustrates how to compute the irradiance at the sensor, which we call the optical image. This inserts a 'realistic' camera with a fisheye lens, for a large effect. An array of different lenses are available in the data/lens directory.  Many lens parameters can be set using the recipe.set() commands.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/fisheyelens.png" width="450" height="300">
</p>


