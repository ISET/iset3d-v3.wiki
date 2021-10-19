## Relevant tutorials

* [**t_piIntro.mlx**](https://htmlpreview.github.io/?https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro.html)

To get started quickly, we walk through **t_piIntro_start** in the sub-directory 'Introduction' of the tutorials folder. 

***

## ISET3d recipe
The most important ISET3d object is a rendering **recipe**, a Matlab class that has many different methods. The tutorial **t_piIntro_start** begins by calling **piRecipeDefault** to read a very simple scene, the sphere, and return a recipe (**thisR**).  (There are about 15 different scenes stored in the repository: ISET3d/data/V3).

```
thisR = piRecipeDefault('scene name','sphere');
Read 1 materials
Reading C4D geometry information. 
```

The function piRecipeDefault('scene name','sphere') calls **piRead** to open the PBRT scene file called 'sphere'.  piRead parses the scene file contents and stores them in thisR.  

The listing of thisR shows its main slots, describing the camera (optics), sensor (film), rendering properties, and scene contents (assets, materials, lights, textures).  

```
>> thisR

thisR = 

  recipe with properties:

            camera: [1×1 struct]
           sampler: [1×1 struct]
              film: [1×1 struct]
            filter: [0×0 struct]
        integrator: [1×1 struct]
          renderer: []
            lookAt: [1×1 struct]
             scale: []
             world: {5×1 cell}
            lights: {1×0 cell}
    transformTimes: [0×0 struct]
         inputFile: '/Users/wandell/Documents/MATLAB/iset3d/data/V3/sphere/sphere.pbrt'
        outputFile: '/Users/wandell/Documents/MATLAB/iset3d/local/sphere/sphere.pbrt'
      renderedFile: ''
           version: 3
         materials: [1×1 struct]
          textures: [1×1 struct]
            assets: [1×1 tree]
          exporter: 'C4D'
             media: []
          metadata: []
         recipeVer: 2

>> 
```

In addition to storing parameters, the recipe class has many methods. The most important ones are the 'set' and 'get' methods, as in

```
thisR.get('parameter')
thisR.set('parameter',val)
```

Notice that when we read the 'sphere' recipe, the slot for 'lights' is empty.  So, to render a visible image, we need to add a light. We do that with the 'set' command:

```
% Add a point light, needed by this scene.
pointLight = piLightCreate('point','type','point','cameracoordinate', true);
thisR.set('light','add',pointLight);
```

You can change many different recipe parameters using thisR.set(), and read many recipe values using thisR.get(). This type of object-oriented programming makes the code relatively easy to read and also means that the correct way to address parameters is confined to the set/get methods.

## Rendering a recipe

To render the scene, you write the recipe to disk and then render it. 

**piWrite** converts the recipe into a PBRT scene text file in a directory specified in the recipe itself (outputFile).  By default the output file is placed in the 'local' directory of ISET3d.
```
piWrite(thisR);
```

**piRender** calls the PBRT Docker container to render the new scene text file in ISET3d/local/
```
scene = piRender(thisR);
```

By default the piRender function returns the radiance (or irradiance if the recipe includes a lens) as well as a depth map.  These are in the format used by ISETCam (or ISETBio if you're using that instead).

You can bring the scene up in a window using
```
sceneWindow(scene);
```
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/sphere.png" width="600" >
</p>

This sequence of operations is used so often (write, render, show) that there is special function that bundles them
```
scene = piWRS(thisR);
```

That's it.   On to [ISET3d editing](ISET3d-editing).

