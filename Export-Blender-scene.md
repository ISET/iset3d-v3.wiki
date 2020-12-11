[Back to Blender](Blender)

## Export the Blender scene
* Open the `Render Properties` tab (circled in yellow below).

![](https://i.imgur.com/YQrEFz3.png)

* Open the drop-down menu for `Render Engine` and select `PBRT_Renderer` (circled in red above).
* Scroll down to the `PBRT Render settings`.
* For the `Output folder path`:
  * Navigate to your choice of output folder for the exporter outputs.
  * Click the gear icon in the upper right corner and uncheck `Relative Path`.
  * Click `Accept`.
* By default, the `Sampler` is set to `halton` and `Samples` is set to 100. 
  * You can adjust the number of samples to halt on by clicking on the `Samples` box to edit it.
* Scroll all the way down and click the `Export scene` button.
  * If an error occurs, left-click an object to select an object in the scene, then click the `Export scene` button again.

## Set up Blender output for iset3d
* The image will be exported as a .pbrt file named 'test00001.pbrt' into the output folder you selected above, along with a 'meshes' folder and a 'textures' folder. The 'textures' folder will be empty.
* Move/copy the .pbrt file and the 'meshes' folder into a new folder within the local/scenes directory of your iset3d installation. This folder will be ignored by github, so it won't be synced up with the repository. You will be able to point to your new folder and your pbrt file in our [Blender tutorial](https://github.com/ISET/iset3d/blob/blender/tutorials/blender/t_piIntro_Blender.m) in iset3d.