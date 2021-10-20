## Relevant tutorials

* [**t_assets.mlx**](https://htmlpreview.github.io/?https://github.com/ISET/iset3d/blob/master/tutorials/assets/t_assets.html)
* [**t_materials.mlx**](https://htmlpreview.github.io/?https://github.com/ISET/iset3d/blob/master/tutorials/materials/t_materials.html)

An ISET3d recipe contains a PBRT scene (including assets, materials, lights, and textures). We provide ways to edit a recipe once it is created, by manipulating its various components. These tutorial scripts help show how to do it:

[Detail here for later.](Read-Write-functions).  Not sure which are the right scripts here, yet.

***

## Assets

A recipe typically includes information about the scene assets (the objects rendered in the scene). This code reads and renders a simple scene we often use to test the code and illustrate editing. 

```
thisR = piRecipeDefault('scene name', 'SimpleScene');
piWrite(thisR); 
scene = piRender(thisR);  % The render returns a scene because the optics are a pinhole
sceneWindow(scene);       % This is an ISETCam window
```
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/simpleScene.png" width="450" >
</p>

The scene has a collection of assets - the human-like figures, the dark plane at the top, the red sphere. The assets and their transformations are stored in the recipe, and we can visualize the asset tree this way.

    thisR.assets.show;

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/simpleSceneAssets.png" width="650" >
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

A set() command can change the position of an asset.  In this case, we translate the sphere to the left and forward.  And we rotate the blue figure 3m away (figure_3m_O) around the z axis.

```
thisR.set('asset','Sphere_O','translate',[-2 0 2]);
thisR.set('asset','figure_3m_O','rotate',[0 0 30]);
piWrite(thisR); scene = piRender(thisR); sceneWindow(scene);
```

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/simpleSceneTR.png" width="450" >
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
<img src="https://github.com/iset/iset3d/wiki/images/workflow/simpleSceneGreen.png" width="450" >
</p>

There are many color properties of a material, and there are many types of materials (including glass, mirrors, matte and so forth).  You can specify material properties with RGB values or with full spectral functions.

On to [Rendering](ISET3d-rendering)

