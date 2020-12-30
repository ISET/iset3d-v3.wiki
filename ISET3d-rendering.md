* t_piIntro_fisheyelens
* t_piCamera

***

## Rendering
Any PBRT file arranged in the proper directory structure can be rendered.  We cannot parse the PBRT text files to find the assets and materials, but even so we copy the scene and its related files and use *piRender* to create these images.

### Radiance

Here is an example of a chess set that we found online.  We read it and by default set the camera to a 'perspective', which means a pinhole camera.  
```
thisR = piRecipeDefault('scene name','chessSet');
thisR.set('film resolution',[300 200]);
thisR.set('rays per pixel',64);   % Number of rays set the quality.
>> thisR.get('camera')

ans = 

  struct with fields:

       type: 'Camera'
    subtype: 'perspective'
        fov: [1×1 struct]
```

The basic *piWrite followed by *piRender* produces this scene.

```
piWrite(thisR); 
scene = piRender(thisR);
sceneWindow(scene);
```

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow_chessSetScene.png" width="450" height="300">
</p>


## Irradiance 
[**t_piIntro_fisheyelens**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_fisheyelens.m).  Illustrates how to compute the irradiance at the sensor, which we call the optical image. This inserts a 'realistic' camera with a fisheye lens, for a large effect. An array of different lenses are available in the data/lens directory.  Many lens parameters can be set using the recipe.set() commands.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/fisheyelens.png" width="450" height="300">
</p>


### Depth

### Metadata

## Example

