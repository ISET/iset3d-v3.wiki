ISET3D includes a number of tutorial scripts (t_piIntro*) to help users explore the ISET3d functions (iset3d/tutorials/*).  This page briefly describes two of the scripts in the 'Introduction' sub-directory.

## Creating a recipe
The most important ISET3d object is a rendering **recipe**, a Matlab class that has many different methods. To use ISET3d you must understand something about the recipe class.

There are a number of PBRT scenes in the ISET3d GitHub repository within the data/V3 directory. The tutorial [**t_piIntro_start**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_start.m) begins with the function piRecipeDefault which reads in a particularly simple scene, the sphere.

```
>> thisR = piRecipeDefault('scene name','sphere');
Read 1 materials
Reading C4D geometry information.
>> 
```

The variable **thisR** is an instance of the recipe class.  For now, the main thing to know is this:  When we invoked piRecipeDefault('scene name','sphere'), that function called **piRead**.  The piRead function opened the PBRT scene file and parsed its contents.  The data in the scene file were stored in thisR. 

The recipe contains a data and rendering parameters that will be used to render the scene. There is no reason to worry about most of these slots now.  But from the listing below, you can see that many of the slots describe camera (optics), sensor (film), rendering properties, and scene contents (assets, materials, lights, textures).  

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

The recipe class also has many methods. The ones that will be the most important for you are the 'set' and 'get' methods, as in

```
thisR.get('parameter')
thisR.set('parameter',val)
```

More on these later, but in general we try edit the recipes by calls to thisR.set().  This type of object programming makes the code relatively easy to read.

## Rendering a recipe

To render a recipe, we write it out.  This command is simply

```
piWrite(thisR);
```

The piWrite command converts the recipe into a PBRT scene text file written out in directory specified in the recipe itself (outputFile).  By default we place the output file in the 'local' directory of ISET3d.

To call the Docker container that renders the new scene text file using PBRT we call

```
scene = piRender(thisR);
```

The piRender function sets up the Docker environment so that the container can read the modified PBRT file and write the spectral radiance (or irradiance if your recipe has a lens).  The piRender function also reads the data that is written out by PBRT, returning it in the form of an ISETCam/Bio scene structure, or if there is a lens an optical image structure.

That's it.   On to editing.

