[Back to Cinema4D](cinema4d)


* Some pictures to see what is meant by **render settings** and the other parameters (e.g., **gamma**)
* Overview of the options for the rendering settings

### Render Settings

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_render_settings.png">
</p>

One of the harder aspects of replicating the Cornell box within Cinema4D is the lighting effect within the room that reflects the color from the walls onto the boxes. However this can easily be achieved by changing your **render settings** and adding the effect **global illumination**, this will cause the light to bounce off of multiple surfaces which will cause the boxes' walls to have a similar to the ones on the wall adjacent. If the scene is a bit dark, you can increase the **gamma**.The number of times the light bounces can be increased by choosing a **secondary method** and increasing the **diffuse depth** up to 8 times. Another thing you can do to improve the lighting within the room is to select the **area light** when creating a light source within your scene so the entire room is well lit. You can change the strength and intensity of the light by playing around in the render settings such as adding the **glow** effect to brighten up the inside of the room, or by increasing the intensity of the light in the **General** tab above 100%. 

### Lighting Types


<img src="https://github.com/isetcam/iset3d/wiki/images/C4D_lighting_examples.jpeg">
</p>

In Cinema4D there is a variety of lighting options as shown in the image above which are all useful for particular scenes.
For example the area light is good for lighting scenes such as the Cornell box which requires the entire room to be illuminated however the spot light would be the better choice if you are focusing on one object within your scene. You can choose a specific light by selecting the **create tab** along the top of screen and then hovering over the **light button**. 

### Light Settings

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_light_settings.png">
</p>

If you want change the attributes of one of the light sources within your scene instead of all of them in the render settings you can select the light source you want to change and alter it in the **bottom right** of the screen. There you can control things such as color, brightness, falloff and other properties, and for adjusting density and color of each light's shadows. These options are all helpful when creating a detailed scene.

### Exporting to PBRT

When exporting files from Cinema4D to PBRT you should be aware of which light sources are compatible and correctly translate over to PBRT. You can find which light sources can be exported from Cinema4D and which are ignored in the table below. Some of the light sources such as the spot and target lights are not ignored by the exporter however are unclassified within the geometry file of the PBRT.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_to_pbrt_lights.png">
</p>




