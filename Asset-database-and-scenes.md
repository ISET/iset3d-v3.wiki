We created a project in Flywheel called Graphics assets.  

Note - we think we are going to add the scene-geomtry array of structs as a slot in the render recipe.

### Assets
The session store individual assets, such as a car or people or a bus, as a collection of files.  These files are (c4d, obj, mtl, zip file of pbrt graphics resources). Typically we download just the zip file, which contains everything we need for the PBRT rendering of this asset.

### Building scenes
When we create a complex driving scene, we use the scitran SDK to select multiple assets that will be part of the scene.

The geometry of the assets in the scene is described by the scene-geometry, an array of structs created by iset3d.  The scene-geometry array of structs defines properties of the assets, camera and lights. 

The field of the structs looks like this
```
  struct with fields:

        size: [1×1 struct]
        name: 'SubaruXV_lightfront_left'
      rotate: [0 0 0 0]
    position: [3.1798 1.1828 1.0976]
       child: []
```

### The PBRT resources file (zip)

Within the zip file there is also a scene-geometry file, typically named xxxx_geometry.pbrt.  This file describes the relative paths to the asset components, as well as the material assigned to each component.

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
The Include defines the path to the mesh object.  The NamedMaterial describes the material properties for this mesh.

We assemble a whole scene using tools in scitran and iset3d.  These tools find assets (scitran), manipulate the positions of the assets, cameras, lights and the material properties (iset3d). The information about the specific scene is stored in the scene recipe and in the scene-geometry array of structs.



