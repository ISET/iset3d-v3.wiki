# Creating Cinema4D scenes for ISET3d

In which our heroes make notes about the important things that they learned to go and create 

* The Cornell box
* Materials
* Dimensions
* Inter-reflections

<p align="left">
This is a Cornell box. <br>
Original: height 665, weight 708 <br>
<img src="https://github.com/isetcam/iset3d/wiki/images/Cornell_box_lighting.png" width="250" height="235">
</p>


## The Cornell box
The Cornell Box is a scene first built in 1984 to compare a computer rendering of a scene with a photograph of the scene. This is important to our project since it is a good indicator of the accuracy of our methods of simulating 3d scenes and the performance of cameras. The goal of this section of the project is to use  ISET3d, PBRT and ISETCam to calculate a simulated camera image of the Cornell Box modeled in Cinema4D. Then, by comparing the simulated and real images, we hope to affirm our capabilities for accurately simulating scenes, optics, and imaging sensors. 
### Lighting

* Some pictures to see what is meant by **render settings** and the other parameters (e.g., **gamma**)
* Overview of the options for the rendering settings

One of the harder aspects of replicating the Cornell box within Cinema4D is the lighting effect within the room that reflects the color from the walls onto the boxes. However this can easily be achieved by changing your **render settings** and adding the effect **global illumination**, this will cause the light to bounce off of multiple surfaces which will cause the boxes' walls to have a similar to the ones on the wall adjacent. If the scene is a bit dark, you can increase the **gamma**.The number of times the light bounces can be increased by choosing a **secondary method** and increasing the **diffuse depth** up to 8 times. Another thing you can do to improve the lighting within the room is to select the **area light** when creating a light source within your scene so the entire room is well lit. You can change the strength and intensity of the light by playing around in the render settings such as adding the **glow** effect to brighten up the inside of the room, or by increasing the intensity of the light in the **General** tab above 100%. 

### Spatial dimensions (setting the physical units)

Another step that has to be taken if you want to create your scene with the correct dimensions can be done by scaling down your entire scene to the size that you want, this can be achieved using a few different methods. One method you can use is by scaling all of your objects individually which you can do by holding down the **T key** and adjusting the size of the object with your mouse, if you want whole number when adjusting the size you can hold down the **shift key** at the same time. However if you would like to scale down your entire scene at the same time you can select all of the objects that you would like to scale down and drag them under one object which you make the **parent object**, that causes all of the objects under the parent object to scale down with the parent object if you change the size of it.

### Materials

Materials are one of the most important topics in Cinema4d when it comes to creating realistic scenes. Materials can be created and adjusted in the **Material Manager**. In the **Material Manager**, you will find 12 channels that control the different aspects of your material. Using these, you can simulate materials like glass, wood, plastic, etc. 

### Color channel

#### Textures

You can input your own images on materials by going into the color channel in the material editor and clicking on the **(...) button** and selecting an image from your computer.

<p align="left">
<img src="https://github.com/isetcam/iset3d/wiki/images/Textures_C4D.png" width="800" height="470">
</p>

### Diffusion channel

The diffusion channel lets you darken the object in specific areas using a diffusion map. This makes the object appear more dirty and realistic. On the diffusion page you will find a total of seven options which allow you to tweak the details of the diffusion to your liking.

#### Brightness

The slider in this option changes the brightness of the channel’s color and functions like a multiplier.

#### Affect Luminance, Affect Specular, Affect Reflection

Enabling these options will let the diffusion affect the luminance, specular, and reflection respectively, giving the object a more realistic look. The darker the area in the diffusion map, the darker the corresponding region of reflectance, luminance, and specularity. The specular channel is on by default because it adds to the realism greatly.

#### Texture

This option lets you select or define a 2d texture for your object.

#### Mix Mode

This option lets you mix the colors and textures using one of its four modes:

##### Normal

In normal mode, mix strength determines the opacity of the texture. In Cinema4D, textures are placed above the color, which means if you set the opacity to 100% you will only be able to see the texture.

##### Add, Subtract, Multiply

In these three modes, the RGB values of the color will be added to, subtracted from, or multiplied to the RGB values of the texture. For example, given a texture and color with values 20/10/20 and 5/5/5 respectively, the add mode will result in 25/15/25, and the subtract and multiplication modes will give 15/5/15 and 100/50/100. Values won't be clamped.

#### Mix Strength

This option defines the mixing proportion of the texture and color or brightness and transparency of the texture, depending on the selected mode.

### Transparency channel

This channel lets you define the transparency of the material with a slider. As the transparency increases, color is lost. You can also load a texture in as a transparency map. The brighter the pixel on the map, the more transparent it is. This channel has 17 options.

#### Refraction Preset

Here you can find numerous presets that will give the correct refraction value for the material chosen.

#### Refraction

Here you can change the refraction value to simulate your desired material.

#### Total Internal Reflection, Exit Reflections

These reflections can be enabled if Internal and Exit reflections are desired.

#### Fresnel Reflectivity

This option controls the strength of Fresnel reflections. (What is Fresnel reflection).

#### Additive

Usually, a material’s color will be reduced as it turns more transparent. This makes the object more realistic. If this effect is not desired, you can enable this option.

#### Absorption

As light passes through an object, the light changes color and weakens to some extent. The following absorption options can simulate this.

##### Absorption Color

This is the color multiplied by the Color at the top of the transparency channel when the light has traveled the Absorption Distance.

##### Absorption Distance

This defined the distance a ray of light must travel before the Absorption Color and Color are multiplied. The smaller the value, the more intense the Absorption color will be.

#### Blurriness

Blurs the transparency. The dispersion value controls the strength of the blur. 

#### Min and Max Samples

Increasing these values gives a higher quality blur, but increases render time. Cinema4D uses samples to control the blur effect. Samples are concentrated where they are most needed. Max Samples defines the number used for the most important areas and Min Samples defines the number for the least important.

#### Accuracy

This option controls the number of samples per shading point. At 100%, the number defined in Max Samples will be used in critical areas. Lower the value to reduce the samples used. Increasing Accuracy gives a more accurate blur but more render time.


## Inserting images


