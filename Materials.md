See

* **t_piIntro_material**
* **tls_materials.mlx**
* **t_materials.m**

***

## Material
Each recipe has a slot where it stores a list of materials.
```
>> thisR.materials

ans = 

  struct with fields:

                   list: {[1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]}
    inputFile_materials: '/Users/wandell/Documents/MATLAB/iset3d/data/V3/sphere/sphere_materials.pbrt'
                    lib: [1×1 struct]
             outputfile: '/Users/wandell/Documents/MATLAB/iset3d/local/sphere/sphere_materials.pbrt'

```
An individual material is defined by a structure that defines the parameters of that instance of the material.  This is an instance of a glass material.

```
>> thisR.materials.list{3}

ans = 

  struct with fields:

              name: 'glass'
      fluorescence: [1×1 struct]
     concentration: [1×1 struct]
              type: 'glass'
                kr: [1×1 struct]
                kt: [1×1 struct]
               eta: [1×1 struct]
        uroughness: [1×1 struct]
        vroughness: [1×1 struct]
    remaproughness: [1×1 struct]

```
Each asset is associated with a particular material in the recipe list.  
```
>> thisR.get('asset','Sphere_O','material')

ans = 

  struct with fields:

             name: 'mirror2'
     fluorescence: [1×1 struct]
    concentration: [1×1 struct]
             type: 'mirror'
               kr: [1×1 struct]
```

## Example (**t_piIntro_material.m**)
This tutorial starts with the simple sphere, adds an environmental light, and then changes the sphere from a matte surface, to glass, and then a mirror. 

```
sceneName = 'sphere';
thisR = piRecipeDefault('scene name',sceneName);
% thisR = piLightAdd(thisR, 'type', 'point', 'camera coordinate', true);

thisR = piLightAdd(thisR, 'type', 'distant', ...
    'light spectrum', [9000 0.001],...
    'camera coordinate', true);

thisR.set('film resolution',[200 150]);
thisR.set('rays per pixel',32);
thisR.set('fov',45);
thisR.set('nbounces',5);
```

## OLD:  SimpleScene Example
The SimpleScene example changes an object from a general material (uber) to glass and then to mirror. To render glass and mirror it is important to increase the number of ray bounces, and this is illustrated as well. 

The three ISETCam material scenes, without the labels, that will appear in the sceneWindow are:
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/04Material.png" width="800" height="200">
</p>
***

PBRT includes parameters that control material appearance.  These parameters have a very large impact on the quality of the rendering.  When we import scenes into PBRT from other programmers (e.g., Blender), the material properties are not always assigned good values.  To enable us to adjust the properties for glass, mirrors, specular metals we built a set of special routines.

The tools built here were designed to work well two workflows. 

* Beginning with Cinema 4D, use the PBRT exporter tool to convert to PBRT files.
* Beginning with Blender, export the scene to Cinema 4D (FBX format), read it into Cinema 4D and export as above

Details about installing Blender and the PBRT exporter can be found [on this page](Blender-Cinema4D-to-PBRT).

Version 3 files will not be rendered by PBRT-V2.  We don't have a systematic approach to managing the material properties from the older Version 2 files.  We did our best with those by hand-editing some of the scenes.

## Materials management

### Types
Includes transparent glass, specular metals, uber material and such

### Reflectance
Includes setting the reflectance values as a function of wavelength

### Fluorescence
Includes how we make a material fluorescent




