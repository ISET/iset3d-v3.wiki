There are many materials in ISET3D with various properties. Sometimes it can be difficult to visualize how changing a property will change your scene. The purpose of this page is to expose you to 4 important materials (matte, uber, plastic, and glass) and explore their properties. Additionally, the two ways to change spectral properties of a material are shown: 
1. Assigning RGB values
2. Assigning Spectral Reflectance Values

This page uses images created in the tutorial `t_materials_properties.m`. More information about the properties each material type has can be found in the `piMaterialCreate.m` function. 

Before beginning the tutorial, we will discuss the different types of reflections and useful functions when dealing with materials.

## Reflections
Many of the materials used in ISET3D have properties determining their reflectivity. These properties could include one or more of the 4 basic categories of reflection: diffuse, glossy specular, perfect specular, and retro-reflective. Diffuse reflection on a surface represents the light that is reflected uniformly in all directions. Glossy specular surfaces scatter light at an angle that disperses in many directions. Perfect specular reflection is when the light is reflected at an angle in a small number of directions. Retro-reflective surfaces reflect the light back along the incident angle and scatter it in many directions. A visualization of these different surface reflections can be seen in Figure 1, taken from the [PBRT Textbook, Chapter 8](http://www.pbr-book.org/3ed-2018/Reflection_Models.html). A full description of the reflection models used in PBRT can be found there as well.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/reflection_models.PNG" width="60%" height="60%"> <br/> 
Figure 1: Reflection Models: (a) diffuse, (b) glossy specular, (c) perfect specular, (d) retro-reflective
</p>  

## Useful Functions
In this tutorial, there are several useful functions to understand. 
* `piMaterialCreate(materialName, 'type', materialType)` creates a new material. The name can be anything you would like and the type must be chosen from the options in the function. When new materials are made, their properties appear empty. However, when pbrt renders them, the default values are used.
* `thisR.get('material', materialName, 'propFlag value')` gets a property value of a material, where propFlag is the property's flag.
* `thisR.set('material', materialName, 'propFlag value', #)` sets a property value.
* `thisR.get('material print')` prints the material list.

## Tutorial: [`t_materials_properties.m`]("https://github.com/isetcam/iset3d/tutorials/materials/t_materials_properties.m") 
### The Scene
The scene used in this tutorial is shown in Figure 2. It is a matte sphere with 2 lights illuminating it, a distant light and an environment light. A distant light source is placed at infinity and the light from it arrives to the scene from a single direction. An environment light is an infinite light with an image map casting illumination from many, if not all, directions. In this tutorial, the image map shown in Figure 3 is used. 

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/ref_Sphere.png" width="50%" height="50%"> <br/> 
Figure 2: Reference Scene
</p>  

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/imageMapEx.png" width="50%" height="50%"> <br/> 
Figure 3: Image Map
</p>  

Imagine the image is pasted to the inside of a sphere. Then, each pixel's spherical coordinate is found and used to trace the light rays in the scene. More information about this can be found in the [PBRT textbook, Chapter 12](http://www.pbr-book.org/3ed-2018/Light_Sources/Infinite_Area_Lights.html). To better visualize this, a mirror sphere is placed in the scene. The mirror sphere should reflect the part of the environment behind the camera. We can flip the camera 180 degrees to see if this is accurate. Figure 4 shows (a) the mirror sphere in the scene and (b) the flipped camera view. We can spot similarities in the reflected treeline on the mirror and treeline shown after flipping the view. The code to recreate these images is in [`t_materials_properties.m`]("https://github.com/isetcam/iset3d/tutorials/materials/t_materials_properties.m"). Try moving the camera perspective more to better understand the environment light.

<p align="center">
(a)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/mirrorALT.png" width="40%" height="40%"> 
(b)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/mirror_flippedALT.png" width="40%" height="40%"> <br/> 
Figure 4: (a) mirror sphere in envrinoment light and (b) flipped camera view
</p>  


### Matte Properties
The matte material is a purely diffuse surface meaning that all the light incident upon it is scattered at many angles. It has only 2 properties: the diffuse reflectivity and the sigma parameter. The diffuse reflectivity (kd) of a surface is the light that is reflected uniformly in all directions, as explained previously. Sigma is a scalar roughness parameter that represents. This parameter based off two concepts, Lambertian reflection and the Oren-Nayar Model. Lambertian reflection is the case when all the light incident on a surface is uniformly distributed in all directions. The Oren-Nayar model treats V-shaped micro-facets on a surface as each being a Lambertian reflector. The sigma value is the standard deviation of the microfacets' orientation angle. Now understanding sigma, we can see that sigma=0 means all the microfacets on a surface have the same orientation angle. As sigma is increased, the variation of the orientation angles increases. More information about this can be found in the PBRT Textbook, Chapter 8 at these two links: [Lambertian Reflection](http://www.pbr-book.org/3ed-2018/Reflection_Models/Lambertian_Reflection.html) and [Oren-Nayar Model](http://www.pbr-book.org/3ed-2018/Reflection_Models/Microfacet_Models.html)

In this tutorial, the kd value is changed to reflect green light by setting the RGB values to [0 0.4 0]. The sigma value is first set to 0, which is the ideal property of a matte surface. The results of this are shown in Figure 4a. 
```
thisR.set('material', 'white', 'kd value', [0 0.4 0]);
thisR.set('material', 'white', 'sigma value', 0);
```

The sigma value is then changed to 100. The results are shown in Figure 4b. 
```
thisR.set('material', 'white', 'sigma value', 100);
```
<p align="center">
a. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matte_sig0.png" width="40%" height="40%"> 
b. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matte_sig100.png" width="40%" height="40%"> <br/> 
Figure 4: Green Matte sphere with (a) ideal reflection and (b) non-ideal reflection
</p>  

It appears that changing sigma to 100 decreased the brightness of the center region and increased it in the outer edges of the sphere. We can understand this quantitatively by comparing the average radiance values in a center region and in a fringe region of the sphere. These regions are shown in Figure 5 and the results are shown in Figures 6 and 7. In Figure 6, with the ideal reflection shown, we can see that the center is much brighter than the fringe region with the ratio of their peaks being about 1.4. With the non-ideal reflection shown in Figure 6, the fringe radiance remains almost the same but the center radiance decreases significantly. The ratio between center and fringe here is about 0.8. These results match up with what we can see in the two scenes.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/sphere_ROI.PNG" width="75%" height="75%"> <br/>
Figure 5: Regions of Interest on sphere
</p>  

<p align="center">
a. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matteRad_sig0.png" width="45%" height="45%"> 
b. <img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/matteRad_sig100.png" width="45%" height="45%"> <br/> 
Figure 6: Radiance with (a) sigma=0 and (b) sigma=100
</p>  

### Uber Properties 
With a better understanding of matte properties, we now change the sphere's material to uber. Uber is not a real material, however it is a useful "kitchen sink" material that is a mixture of several materials. Because of this, it has many properties. We will focus on just three in this tutorial: diffuse reflectivity (kd), specular reflectivity (kr), and  glossy reflectivity (ks). 
 
The first thing we have to do is create the uber material and add it to our material list:
```
uberName = 'uber';
uber = piMaterialCreate(uberName, 'type', 'uber');
thisR.set('material', 'add', uber);
```
Then we can assign material to the sphere:
```
assetName = '005ID_Sphere_O';
thisR.set('asset', assetName, 'material name', uberName);
```
#### Diffuse Reflectivity
Once we have the material assigned to the sphere, we adjust the diffuse property to a blue color. Instead of using RGB values, this time we create a reflectance array then convert it to PBRT's spd format. We then assign this to the kd value. The results of this are shown in Figure 8. As with the matte material, we plot the radiance values in the center and fringe regions. This is shown in Figure 8. Unsurprisingly, there is a lot of radiance coming through the blue channel for both regions. 

```
wave = 400:10:700;
reflectance = 0.1*ones(1,length(wave));
reflectance(11:end)=0;
spd = piMaterialCreateSPD(wave, reflectance);
thisR.set('material', uberName, 'kd value', spd);
```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uber_1.png" width="50%" height="50%"> <br/>
Figure 7: Uber material with kd set 
</p>  

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uberRad_1.png" width="45%" height="45%"> <br/>
Figure 8: Radiance of uber sphere with only kd set 
</p>

#### Specular Reflectivity
Lastly, we'll assign the specular reflectivity to reflect red light. The reflectance array method is used again. Figure 11 shows the resulting scene.
```
ref_kr = zeros(1, length(wave));
ref_kr(wave>600) = 1;
spd = piMaterialCreateSPD(wave, ref_kr);
thisR.set('material', uberName, 'kr value', spd);
```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uber_2.png" width="50%" height="50%"> <br/>
Figure 11: Radiance of uber sphere with kd, ks, & kr set 
</p>

The biggest change we notice here is a red-ish ring around the edge of sphere. So the specular reflectivity is affecting the reflections in the outer region more than it is the reflections in the center. We can see that this is true from the radiance plots in Figure 12. We can see the diffuse and glossy reflectivity affects in the blue and green channels. Now we see the specular reflection of red light in the fringe regions, but not in the center region.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uberRad_2.png" width="45%" height="45%"> <br/>
Figure 12: Radiance of uber sphere with kd, ks, & kr set 
</p>

#### Glossy Reflectivity
Next, we'll assign the glossy reflectivity to reflect green using the reflectance array method. The resulting scene is shown in Figure 9.  
```
ref_g = zeros(1, length(wave));
ref_g(wave>500 & wave<600) = 1;
spd = piMaterialCreateSPD(wave, ref_g);
thisR.set('material', uberName, 'ks value', spd);
```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uber_3.png" width="50%" height="50%"> <br/>
Figure 9: Uber material with kd & ks set
</p>

In this scene we can see a green-like spot in the center of the sphere. This brighter spot is due to the distant light we added earlier. Since we have set the light to be coming from the camera's coordinates and set the surface to be glossy, we are seeing the green component of the distant light reflected back at us. There also seems to be a change in color at the edges of the sphere, due to the environment light. As before, we can analyze this quantitatively with radiance plots shown in Figure 10.   

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/uberRad_3.png" width="45%" height="45%"> <br/>
Figure 10: Radiance of uber sphere with only kd & ks set 
</p>

Similar to figure 8, there is a lot of blue light reflected off the sphere in both regions. However, now there is a substantial amount of green light reflected back. There is much more being reflected back from the center region because of both lights illuminating it. There is still green being reflected from the fringe region because the environmental light is illuminating it from all directions.


### Plastic Properties
The plastic material has two spectral properties: diffuse and glossy specular. 

After making the plastic material and setting it to the sphere like we did for the uber material, we can set the reflection properties.

#### Diffuse Reflection
We'll start with the diffuse reflection. 
Instead of using RGB values or spectrum arrays like we did previously, we use the tongue reflectivity dataset from isetcam. We start by using `ieReadSpectra` to interpolate the dataset to fit our wavelength array. The dataset contains the radiance information for 12 subjects, so we can arbitrarily decide which subset to use. Then the steps are much like those for the spectrum array. The resulting scene is shown in Figure #. 
```
tongueRefs = ieReadSpectra('tongue', wave);
thisRef = tongueRefs(:, 7);
spdRef = piMaterialCreateSPD(wave, thisRef);
thisR.set('material', plasticName, 'kd value', spdRef);
``` 
 

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/plastic_1.png" width="50%" height="50%"> <br/>
Figure 9: Plastic material with kd set
</p>

We can compare the tongue radiance with the sphere's radiance, expecting that they will be similar. We can predict this since we set the tongue data to the diffuse reflection, which should reflect the tongue color uniformly in all directions. Figure # compare the tongue data and the sphere's radiance.

<p align="center">
(a)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/tongueRef.png" width="40%" height="40%">
(b)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/plasticRad_1.png" width="40%" height="40%"> <br/>
Figure 9: Reflectance data of (a) tongue data and (b) sphere
</p>

#### Glossy Specular Reflection
Now we'll set the specular reflection using a spectrum array.

```
ks_val = linspace(1, 0, size(wave,2));
spdRef = piMaterialCreateSPD(wave, ks_val);
thisR.set('material', plasticName, 'ks value', spdRef);
```

The scene with the glossy specularity is displayed in Figure #. We can see some blue-ish highlights now being reflected off of the sphere.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/plastic_2.png" width="50%" height="50%"> <br/>
Figure 9: Plastic material with kd set
</p> 

### Glass Properties
Lastly, we'll explore the properties of glass material. Glass has two spectral properties: transmissivity and specular reflectivity.

As before, we add in glass material to our material list and assign it to the sphere. The glass sphere with its default reflection and transmission coefficients is shown in Figure #. These default coefficient values are both 1. This is possible because as the image is being rendered, the coefficients are normalized so that their summation conserves energy, i.e. all the incident energy is accounted for. 

#### Transmissivity
To understand how changing the transmission coefficient effects the image, we will set the reflection coefficient to 0 in this section.

We change the transmissivity using a spectrum array that is 0 for wavelengths 400 to 500. After 500, the coefficient for the remaining wavelengths increases linearly from 0 to 1. Then we set the reflection coefficient to 0. The resulting scene is in Figure #. We see a reddish color which aligns with the `kt_val` array. 
```
wave = 400:10:700;
kt_val = zeros(1,length(wave));
kt_val(wave>500)=linspace(0,1,20);
spd = piMaterialCreateSPD(wave, kt_val);
thisR.set('material', glassName, 'kt value', spd);

kr_val = zeros(1,length(wave));
spd = piMaterialCreateSPD(wave, kr_val);
thisR.set('material', glassName, 'kr value', spd);  

```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glass_1ALT.png" width="50%" height="50%"> <br/>
Figure 9: Glass - kt set
</p> 

#### Reflection
Now we will add in a reflection coefficient such that `kt` and `kr` sum to 1. Figure # shows the scene. 

```
kr_val = 1-kt_val;
spd = piMaterialCreateSPD(wave, kr_val);
thisR.set('material', glassName, 'kr value', spd);
```
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glass_2ALT.png" width="50%" height="50%"> <br/>
Figure 9: Glass - kt and kr
</p> 

Now we can compare the radiances of the two spheres to see how the reflection affected it quantitatively. Figure # shows the comparison.

<p align="center">
(a)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glassRAD_1.png" width="40%" height="40%"> 
(b)<img src="https://github.com/isetcam/iset3d/wiki/images/material/properties/glassRAD_2.png" width="40%" height="40%"> <br/>
Figure 9: Glass - kt and kr
</p> 


