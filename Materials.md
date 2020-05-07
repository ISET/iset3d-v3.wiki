## Material
[**t_piIntro_material**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_material.m). To creaet a variety of scenes for machine-learning, we program changes in object positions and material properties. The SimpleScene example changes an object from a general material (uber) to glass and then to mirror. To render glass and mirror it is important to increase the number of ray bounces, and this is illustrated as well. 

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




