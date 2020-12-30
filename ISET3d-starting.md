* **t_piIntro_start**

***

To get started quickly, we walk through **t_piIntro_start** in the sub-directory 'Introduction' of the tutorials folder. 

## ISET3d recipe
The most important ISET3d object is a rendering **recipe**, a Matlab class that has many different methods. The tutorial **t_piIntro_start** begins by calling **piRecipeDefault** to read a very simple scene, the sphere.  (There are about 15 different scenes stored in the 'default' directory).

```
>> thisR = piRecipeDefault('scene name','sphere');
Read 1 materials
Reading C4D geometry information.
>> 
```

The variable **thisR** is a recipe.   The function piRecipeDefault('scene name','sphere') called **piRead** to open the PBRT scene file.  It parsed the scene contents and stored them in thisR.  

The listing of thisR shows that is has many slots, describing the camera (optics), sensor (film), rendering properties, and scene contents (assets, materials, lights, textures).  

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

In addition to storing parameters, the recipe class has many methods. The ones that will be the most important for you are the 'set' and 'get' methods, as in

```
thisR.get('parameter')
thisR.set('parameter',val)
```

We change recipes using thisR.set().  We read the current values using thisR.get(). This type of object programming makes the code relatively easy to read.

## Rendering a recipe

To render, we write the recipe to disk and then render it. 

**piWrite** converts the recipe into a PBRT scene text file in a directory specified in the recipe itself (outputFile).  By default we place the output file in the 'local' directory of ISET3d.

**piRender** calls the PBRT Docker container to renders the new scene text file 
```
scene = piRender(thisR);
```

By default the piRender function returns the radiance (or irradiance if the recipe includes a lens) as well as a depth map.  These are in the format used by ISETCam/Bio.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/simpleSceneAssets.png" width="650" height="200">
</p>

That's it.   On to editing.

