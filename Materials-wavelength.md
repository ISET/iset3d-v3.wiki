IN PROGRESS
Materials in ISET3D have several spectrum-related properties depending on their type. For example materials of type 'uber' have 4 spectrum properties and those of type 'plastic' have 2. More information about the properties each material type has can be found in the `piMaterialCreate.m` function. 

Regardless of the specific spectral property, there are three main ways to control a material's reflectance:
1. Assigning RGB values
2. Extracting data from a reflectance file
3. Creating an array of reflectance information

## Tutorial: `t_materials_properties.m`
### The Scene
In this tutorial the scene used in this tutorial is shown in Figure 1. It is a matte sphere with 2 lights, a distant light and an environmental light. A distant light source is placed at infinity and the light from it arrives to the scene from a single direction. An environmental light is an infinite light with an image map casting illumination from many, if not all, directions. In this tutorial, the image map shown in Figure 2 is used. Imagine the image is pasted to the inside of a sphere. Then, each pixel's spherical coordinate is found and used to trace the light rays in the scene.

![refSphere](images/material/ref_Sphere.png)  
*Figure 1: Reference Scene*

![imageMap](images/material/imageMapEx.png) 
*Figure 2: Image Map*

### Useful Functions
In this tutorial, there are several useful functions to understand. 
* `piMaterialCreate(materialName, 'type', materialType)` creates a new material. The name can be anything you would like and the type must be chosen from the options in the function. When new materials are made, their properties appear empty. However, when pbrt renders them, the default values are used.
* `thisR.get('material', materialName, 'propFlag value')` gets a property value of a material, where propFlag is the property's flag.
* `thisR.set('material', materialName, 'propFlag value', #)` sets a property value.
* `thisR.get('material print')` prints the material list.

### Matte Properties
The matte material has 2 properties: the diffuse reflectivity and the sigma parameter. The diffuse reflectivity (kd) of a surface is the light that is reflected uniformly in all directions. It is essentially the property that changes the color of the surface. The sigma parameter comes from the Oren-Nayar model which affects how light is reflected from rough surfaces.

In this tutorial, the kd value is changed to reflect green light by setting the RGB values to [0 0.4 0]. The sigma value is first set to 0, which represents pure Lambertian reflection and is the ideal property of a matte surface. The results of this are shown in Figure 3. 
```
thisR.set('material', 'white', 'kd value', [0 0.4 0]);
thisR.set('material', 'white', 'sigma value', 0);
```
![matte_sig0](images/material/matte_sig0.png)  
*Figure 3: Green Matte sphere with ideal reflection*

The sigma value is then changed to 100. The results are shown in Figure 4. 
```
thisR.set('material', 'white', 'sigma value', 100);
```
![matte_sig100](images/material/matte_sig100.png)  
*Figure 4: Green Matte sphere with non-ideal reflection* 

The two spheres are compared by getting the average radiance values in a center region and in a fringe region. These regions are shown in Figure 5 and the results are shown in Figures 6 and 7. In Figure 6, with the ideal reflection shown, we can see that the center is much brighter than the fringe region with the ratio of their peaks being about 1.4. With the non-ideal reflection shown in Figure 6, the fringe radiance remains almost the same but the center radiance decreases significantly. The ratio between center and fringe here is about 0.8.

![sphere_ROI](images/material/sphere_ROI.PNG)
*Figure 5: Regions of Interest on sphere*

![rad_sig0](images/material/matteRad_sig0.png) ![rad_sig100](images/material/matteRad_sig100.png)   
*Figure 6: Radiance with sigma=0*


*Figure 6: Radiance with sigma=100*

### Uber Properties 
With a better understanding of matte properties, we now change the sphere's material to uber. Uber materials have many properties but we will focus on just three in this tutorial: diffuse reflectivity (kd), glossy reflectivity (ks), and specular reflectivity (kr). 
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
Once we have the material assigned to the sphere, we adjust the diffuse property to a blue color. We do this by creating a reflectance array then converting it to PBRT's spd format:
```
wave = 400:10:700;
reflectance = 0.1*ones(1,length(wave));
reflectance(11:end)=0;
spd = piMaterialCreateSPD(wave, reflectance);
thisR.set('material', uberName, 'kd value', spd);
```


### Getting the current reflectance values
To change the property of a material, you need to know two things: the material name and the type. You can get this information 2 ways:
1. **Using the Material List**- You can print out the material list of a scene, which will print out all the material names and types in the PBRT file.  
`thisR.get('material print')`  

2. **Using An Asset's information**- If you want to change the reflectance of a particular asset, you can print out the material name and type of that asset.  
`matName = thisR.get('asset', assetName, 'material name')`  
`matType = thisR.get('asset', assetName, 'material type')`

Knowing the material name is important for changing the properties of the material and the type is important to know which properties the material has.

To check the current value of a material's property we use the following line of code:  
`kd_orig = thisR.get('material', matName,'kd value')`

### Changing the reflectance using RGB values
The simplest way of changing the reflectance of a material is by assigning it a new RGB value. In this tutorial we make the cube's face blue.  
`thisR.set('material', matName, 'kd value', [0 0 1]);`

![blueCube](images/material/blueCube.PNG)  
*Figure 2: Changed RGB value*

### Changing the reflectance using a data file
We can also extract data from a reflectance file. Here, we use the tongue reflectance file, which is stored in in isetcam's data folder. This dataset contains the tongue reflectance for 12 subjects, we are arbitrarily using subject 7's data here.  
```
wave = 400:10:700;  
tongueRefs = ieReadSpectra('tongue', wave);  
thisRef = tongueRefs(:, 7);
```
*compare tongue spectral info and scene reflectance

### Changing the reflectance by creating an array

*compare input spectrum and scene reflectance
