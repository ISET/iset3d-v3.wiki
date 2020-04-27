* We created a project in Flywheel called Graphics assets.  
* We are using the fname_geometry.pbrt, fname.pbrt, fname_materials.pbrt files and methods
* We think we are going to add the scene-geomtry array of structs as a slot in the render recipe.  We would like piGeometryWrite to be part of piWrite.  Maybe piMaterialRead, too.

### Remote Data Toolbox database

[**t_piIntro_rdt**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_rdt.m)
We store a number of larger PBRT scenes in the cloud.  We retrieve these using the Remote Data Toolbox. This script illustrates how to download one of the files and render it (25 sec).

We have created a small library of 3D PBRT scenes. After installing the RemoteDataToolbox, you can retrieve these scenes using the piPBRTFetch commands.  The piPBRTList command prints a list of the 3D PBRT scenes on the site.  This will change over time.
```
piPBRTList;

  -- Artifacts in Current remote path [ /resources/scenes/pbrt/ ]---


***
11 artifacts 
***
                   ID                   Type             RemPath        
    ________________________________    _____    _______________________

    'ChessSet'                          'zip'    'resources/scenes/pbrt'
    'MultiObject-City-1-Placement-2'    'zip'    'resources/scenes/pbrt'
    'NumbersAtDepth'                    'zip'    'resources/scenes/pbrt'
    'SlantedBar'                        'zip'    'resources/scenes/pbrt'
    'plantsDusk'                        'zip'    'resources/scenes/pbrt'
    'sanmiguel'                         'zip'    'resources/scenes/pbrt'
    'teapot-area'                       'zip'    'resources/scenes/pbrt'
    'texturedPlane'                     'zip'    'resources/scenes/pbrt'
    'villaLights'                       'zip'    'resources/scenes/pbrt'
    'whiteScene'                        'zip'    'resources/scenes/pbrt'
    'yeahright'                         'zip'    'resources/scenes/pbrt'
```
The ISETCam scene window is:
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/02IntroChessSet.png" width="365" height="264">
</p>

### Flywheel database 
[**t_piIntro_flywheel**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_flywheel.m). We store many graphics assets for automotive scenes in a [Flywheel.io](https://flywheel.io) database. By randomly sampling from the assets, we create a large variety of scenes. This script downloads files from Flywheel to create an image of a car. 

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/flywheel.png" width="300" height="224">
</p>

### Creating assets
A typical asset is created via Cinema 4D (C4D).  We adjust the materials and positions and labels using C4D.  Then we save them using the PBRT exporter, which is a C4D plugin. We have been using a directory on Gray. 

The output files from C4D are

* The asset master file (e.g., Car_007.pbrt)
* A file that is included by the master describing the geometry (Car_007_geometry.pbrt)
* A file that describes the materials for different parts of the mesh geomtry (Car_007_materials.pbrt)

There are sub-directories containing texture files (texture) and mesh components (scene) used by this asset.

After additional processing using iset3d, we create a default render recipe just for this asset. The recipe is also stored in the directory as a JSON file (Car_007.json) that includes the rendering parameters for the default view.

### Assets
A session stores a collection of assets of a given type, such as cars, people or a buses.  Each asset has a name, class, material, and geometry structure. 

Each acquisition within a session includes a collection of files that describe a particular asset.  These files are (c4d, obj, mtl, zip file of pbrt graphics resources). To do a PBRT rendering, we download the zip file, which contains everything we need to put this asset into a PBRT scene.

### The PBRT resources file (zip)

The asset's resources file is a zip file.  It contains critical information including the texture, asset-geometry, and materials. 

The asset geometry file (e.g., Car_1_geometry.pbrt) describes the relative paths within the zip-file to the asset components, as well as the material assigned to each component.  This file is a default.  Typically in creating a scene we over-write the Car_1_geometry.pbrt file.

Each asset also has a mat-file in it (e.g., Car_1.mat).  We use this information to modify parts of the asset, such as the material of its parts or the status of its lights. This file contains enough information to reproduce the Car_1_geometry.pbrt file. In fact, when we change a part position or property, we re-write the asset-geometry file. 

This file includes the default position and rotation of each component of the whole object.  For example, a car might have a set of lights, the main car, and a camera pointed at the object.  Each of the 

```
  struct with fields:

        size: [1×1 struct]
        name: 'SubaruXV'
      rotate: [0 0 0 0]
    position: [0 0 0]
       child: [1×73 struct]
```

Note - the asset geometry file is different from the scene geometry file, which describes how we place the assets in the scene.  This is an example of an asset geometry file.

```
# PBRT geometry file converted from C4D exporter output on 2018/7/18 10:34:40.15 
  
ObjectBegin "SubaruXV"
NamedMaterial "SubaruXV_chrome"
Include "scene/PBRT/pbrt-geometry/1_SubaruXV.pbrt" 
NamedMaterial "SubaruXV_others_1"
Include "scene/PBRT/pbrt-geometry/2_SubaruXV.pbrt" 
NamedMaterial "SubaruXV_uber_black"
...
```
The Include defines the path to the mesh object, and the NamedMaterial describes the material properties for this mesh.

### Building scenes

We assemble a scene using tools in scitran and iset3d.  The scitran tools find assets to download. The iset3d tools set and manipulate the positions of the assets, cameras, lights and the material properties. 

The collection of all the information specifying the final scene is stored in the render recipe.  This is a large struct that includes information about the assets, the scene geometry, the camera, and rendering parameters (film resolution, lens properties).

When we are ready to render, the piWrite command takes the information in the render recipe and produces a series of files that govern the PBRT rendering process.  These files are built from the 



