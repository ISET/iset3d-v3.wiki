IN PROGRESS
Materials in ISET3D have several spectrum-related properties depending on their type. For example materials of type 'uber' have 4 spectrum properties and those of type 'plastic' have 2. More information about the properties each material type has can be found in the `piMaterialCreate.m` function. 

Regardless of the specific spectral property, there are three main ways to control a material's reflectance:
1. Assigning RGB values
2. Extracting data from a reflectance file
3. Creating an array of reflectance information

## Tutorial: `t_materials_wavelength.m`
In this tutorial the scene used has a cube with 3 sides visible, each a different color: green, cyan, magenta. We we'll be changing the green face using the three methods described above. The cube in this scene is made up of the material 'uber' which, as previously stated, has 4 spectral properties. We will focus on changing the reflectance by modifying the coefficient of diffuse reflection ('kd').

![](https://github.com/ISET/iset3d/wiki/images/material/refCube.png)
[insert reflectance plot]

### Changing the reflectance using RGB values

### Changing the reflectance using a data file

*compare tongue spectral info and scene reflectance

### Changing the reflectance by creating an array

*compare input spectrum and scene reflectance
