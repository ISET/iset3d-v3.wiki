[Back to Cinema4D](cinema4d)

### Materials

Materials are one of the most important topics in Cinema4d when it comes to creating realistic scenes. Materials can be created and adjusted in the **Material Manager**. In the **Material Manager**, you will find 12 channels that control the different aspects of your material. Using these, you can simulate materials like glass, wood, plastic, etc. 

### Color channel

#### Textures

(Question:  When you enter an image as a texture, does it assign the texture a material type?  Can I enter an image and choose a material type for it that makes the texture more glossy or flat?)

You can input your own images on materials by going into the color channel in the material editor and clicking on the **(...) button** and selecting an image from your computer.

<p align="left">
<img src="https://github.com/isetcam/iset3d/wiki/images/Textures_C4D.png" width="800" height="470">
</p>

### Diffusion channel

The diffusion channel lets you darken the object in specific areas using a diffusion map. This makes the object appear more dirty and realistic. On the diffusion page you will find a total of seven options which allow you to tweak the details of the diffusion to your liking.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_diffusion_channel.png" width="800" height="470">
</p>

(BW:  Eliminating the 'you'.  Let's not overuse.).  The diffusion channel is useful for making an object appear more dirty and thus realistic. The diffusion page has a seven options that adjust the parameters of the diffusion channel.

(I wonder if there is a visual illustration of this 'dirty' effect.  It could be quite useful for the car scenes if we can control it in PBRT.)

#### Brightness

This slider changes the brightness of the channel’s color and functions like a multiplier.

#### Affect Luminance, Affect Specular, Affect Reflection

(BW:  In Psychology Affect means emotion.  I wonder what it means in computer graphics.)

Enabling these options will let the diffusion affect the luminance, specular, and reflection respectively, giving the object a more realistic look. The darker the area in the diffusion map, the darker the corresponding region of reflectance, luminance, and specularity. The specular channel is on by default because it adds to the realism greatly.

#### Texture

This option lets you select or define a 2d texture for your object.

(BW:) This option selects or defines a 2d texture that defines the surface of an object.  The texture has a dramatic impact on what an object looks like.  The same geometric object (a sphere?) with two different textures is shown here:

PUT IN IMAGE.

#### Mix Mode

This option lets you mix the colors and textures using one of its four modes:

This option is useful for mixing colors and textures.  The quantitative mixing has four different modes:

##### Normal

In normal mode, mix strength determines the opacity of the texture. In Cinema4D, textures are placed above the color, which means if you set the opacity to 100% you will only be able to see the texture.

(BW) In normal mode, the "mix strength" determines the texture opacity. In Cinema4D, textures are placed on the top layer of the surface, above the color layer. Thus, setting the texture opacity to 100% means the texture is visible and the color layer is invisible.

##### Add, Subtract, Multiply

(BW: Excellent example!  This kind of example is very helpful to me!) These three modes define how the the color (RGB) values are combined with the texture. For example, given a texture and color with values 20/10/20 and 5/5/5 respectively, the add mode will result in 25/15/25, and the subtract and multiplication modes will give 15/5/15 and 100/50/100. Values won't be clamped (Can Max explain what 'clamped' means mathematically?).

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


### Reflection Channel

#### Mirrors

You can create a mirror by creating a new material and going to the the reflectance channel without changing any other settings then clicking the **add button** under the layers tab and selecting **GGX**. You can also turn the **specular strength** down to zero but that is all you need to do to create a mirror material.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_reflectance_page.png" width="800" height="470">
</p>

Once you have created your mirror material you can add it to scenes such as the Cornell box as shown below.

<img src="https://github.com/isetcam/iset3d/wiki/images/Cornell_box_mirror.png" width="800" height="470">
</p>

