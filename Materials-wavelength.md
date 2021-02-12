IN PROGRESS
Materials in ISET3D have several spectrum-related properties depending on their type. For example materials of type 'uber' have 4 spectrum properties and those of type 'plastic' have 2. More information about the properties each material type has can be found in the `piMaterialCreate.m` function. 

Regardless of the specific spectral property, there are three main ways to control a material's reflectance:
1. Assigning RGB values
2. Extracting data from a reflectance file
3. Creating an array of reflectance information

## Tutorial: `t_materials_wavelength.m`
In this tutorial the scene used has a cube with 3 sides visible, each a different color: green, cyan, magenta, as shown in Figure 1. We we'll be changing the green face using the three methods described above. The cube in this scene is made up of the material 'uber' which, as previously stated, has 4 spectral properties. We will focus on changing the reflectance by modifying the coefficient of diffuse reflection ('kd'). For more information on the properties of other materials, see `piMaterialCreate.m`

![refCube](images/material/refCube.PNG)  
*Figure 1: Reference Scene*

### Getting the current reflectance values
To change the property of a material, you need to know two things: the material name and the type. You can get this information 2 ways:
1. **Using the Material List**- You can print out the material list of a scene, which will print out all the material names and types in the PBRT file.  
`thisR.get('material print')`  

2. **Using An Asset's information**- If you want to change the reflectance of a particular asset, you can print out the material name and type of that asset.  
```
matName = thisR.get('asset', assetName, 'material name')  
matType = thisR.get('asset', assetName, 'material type')
```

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
