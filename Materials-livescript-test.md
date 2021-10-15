# ISET3d: Materials

PBRT scene materials are stored in a simple list attached to the scene **recipe**. A material can be used to describe multiple objects in the scene. Each object node (a leaf) has a slot that specifies the name of its material.

We read and write material properties using the usual set/get method

thisR.get('material',materialName,'parameter')

thisR.set('material',materialName,'parameter',value)

When you read a PBRT scene from Cinema4D it has a list of materials, including matte, glass and mirror. We are in the process of organizing the materials and adding more types so that we can read in pre-defined materials. With PBRT V4.0 the types of materials will grow.

**Table of Contents**

[The base scene](#H_6C6BBD7A) [List the scene materials](#H_AA99F51D) [The material of an asset](#H_CA53CBD5) [Material properties](#H_4914C4FB) [Set material color: RGB format](#H_1456CA7A) [Set material type: glass](#H_FEE0A970) [Set material type: mirror](#H_F69EC45F) [Set material spectral reflectance](#H_25F03426) [Delete unused material](#H_780F83EA)

A material has many properties that define the object's color, surface roughness, specularity, and opacity. The color properties are separated in diffusion reflectance (kd), specular reflectance (ks), and mirror reflectance (kr). We can specify the color in various ways, including RGB and spectral reflectance.

This tutorial illustrates how to set/get material properties and how to create new materials.

**See also**

t\_materials.m, piMaterialCreate, t\_assets, t\_piIntro\*

## **The base scene**

This is the low resolution simple scene. We will introduce a set of material changes

ieInit;

if ~piDockerExists, piDockerConfig; end

thisR = piRecipeDefault('scene name', 'SimpleScene');

Read 1 materials. Read 1 textures. \*\*\*Scene parsed.

thisR.set('film resolution',\[200 150\]);

thisR.set('rays per pixel',32);

thisR.set('fov',45);

thisR.set('nbounces',5);

piWrite(thisR);

Overwriting PBRT file /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/SimpleScene.pbrt

scene = piRender(thisR, 'render type', 'radiance');

Docker container vistalab/pbrt-v3-spectral:latest Docker command docker run -ti --rm --workdir="/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene" --volume="/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene":"/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene" vistalab/pbrt-v3-spectral:latest pbrt --outfile /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/renderings/SimpleScene.dat /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/SimpleScene.pbrt \*\*\* Rendering time for SimpleScene: 3.5 sec \*\*\* Reading image h=150 x w=200 x 31 spectral planes.

scene = sceneSet(scene, 'name', 'reference scene');

sceneWindow(scene);

sceneSet(scene, 'render flag', 'hdr');

![](https://user-images.githubusercontent.com/5490412/137416567-f877f058-3e08-4183-aa4c-7f398d8b7974.png)

## **List the scene materials**

To list the materials in the scene, use this command

thisR.get('material print');

Scene materials: SimpleScene ------------------------------- **name** **type** **\_\_\_\_\_\_\_\_\_** **\_\_\_\_\_** **1** BODY uber **2** GLASS glass **3** Material uber **4** mirror uber **5** uber uber **6** uber\_blue uber -------------------------------

## **The material of an asset**

Each asset (object node in the tree) has a material name. We find the material for an object this way.

% The material of the blue stick figure

assetName = '001\_figure\_3m\_O';

thisR.get('asset',assetName,'material name')

ans = 'uber\_blue'

% The material of the ceiling will become a mirror. For now it is the black surface at the

% ceiling.

assetName = '001\_mirror\_O';

thisR.get('asset',assetName,'material name')

ans = 'mirror'

## **Material properties**

We get a material from its name. We can also get just a specific property.

% Find a material and print its properties

matName = 'uber\_blue';

thisMat = thisR.get('material', matName)

thisMat = _struct with fields:_

name: 'uber\_blue' fluorescence: \[1×1 struct\] concentration: \[1×1 struct\] type: 'uber' kd: \[1×1 struct\] ks: \[1×1 struct\] kr: \[1×1 struct\] kt: \[1×1 struct\] roughness: \[1×1 struct\] uroughness: \[1×1 struct\] vroughness: \[1×1 struct\] eta: \[1×1 struct\] opacity: \[1×1 struct\] remaproughness: \[1×1 struct\]

% Check roughness

roughness = thisR.get('material', matName, 'roughness')

roughness = _struct with fields:_

type: 'float' value: 0.5000

% Check diffuse property

kd = thisR.get('material', matName, 'kd')

kd = _struct with fields:_

type: 'rgb' value: \[0.0477 0.1075 0.3424\]

% Check specular reflection property

ks = thisR.get('material', matName, 'ks')

ks = _struct with fields:_

type: 'rgb' value: \[0.0331 0.0331 0.0331\]

% Check mirror reflection property

kt = thisR.get('material', matName, 'kr')

kt = _struct with fields:_

type: 'rgb' value: \[0.0331 0.0331 0.0331\]

% Check the value of property kd

kdVal = thisR.get('material', matName, 'kd value')

kdVal = 1×3

0.0477 0.1075 0.3424

% Check property type

kdType = thisR.get('material', matName, 'kd type')

kdType = 'rgb'

## **Set material color: RGB format**

The blue guy wants to be green today.

% Change diffuse reflectance to be green

thisR.set('material', matName, 'kd value', \[0 0.5 0\]);

piWrite(thisR);

Overwriting PBRT file /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/SimpleScene.pbrt

scene = piRender(thisR, 'render type', 'radiance');

Docker container vistalab/pbrt-v3-spectral:latest Docker command docker run -ti --rm --workdir="/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene" --volume="/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene":"/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene" vistalab/pbrt-v3-spectral:latest pbrt --outfile /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/renderings/SimpleScene.dat /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/SimpleScene.pbrt \*\*\* Rendering time for SimpleScene: 4.1 sec \*\*\* Reading image h=150 x w=200 x 31 spectral planes.

scene = sceneSet(scene, 'name', 'Change diffuse proerty');

sceneWindow(scene);

![](https://user-images.githubusercontent.com/5490412/137416568-f3638e2c-febd-4d24-9433-b06bc0e21060.png)

## **Set material type: glass**

The blue guy is feeling like glass.

% We are going to turn the blue stick figure into a glass figure.

glass = 'blueGuyGlass';

newMat = piMaterialCreate(glass, 'type', 'glass');

thisR.set('material', 'add', newMat);

% Find the figure asset

% n = thisR.assets.names;

assetName = '001\_figure\_3m\_O';

curName = thisR.get('asset', assetName, 'material name');

disp(\['The current material is',curName\]);

The current material isuber\_blue

% We turn it into glass

thisR.set('asset', assetName, 'material name', glass);

piWrite(thisR);

Overwriting PBRT file /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/SimpleScene.pbrt

scene = piRender(thisR, 'render type', 'radiance');

Docker container vistalab/pbrt-v3-spectral:latest Docker command docker run -ti --rm --workdir="/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene" --volume="/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene":"/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene" vistalab/pbrt-v3-spectral:latest pbrt --outfile /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/renderings/SimpleScene.dat /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/SimpleScene.pbrt \*\*\* Rendering time for SimpleScene: 3.8 sec \*\*\* Reading image h=150 x w=200 x 31 spectral planes.

scene = sceneSet(scene, 'name', 'Change figure to glass');

sceneWindow(scene);

![](https://user-images.githubusercontent.com/5490412/137416569-5a4aa5f8-6775-486b-bb42-5dfa2149c502.png)

## **Set material type: mirror**

% Create a mirror material

materialName = 'newMirror';

newMat = piMaterialCreate(materialName, 'type', 'mirror');

thisR.set('material', 'add', newMat);

% This is the current black ceiling

assetName = '001\_mirror\_O';

curName = thisR.get('asset', assetName, 'material name');

% And now we change it.

thisR.set('asset', assetName, 'material name', materialName);

% And render it

piWrite(thisR);

Overwriting PBRT file /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/SimpleScene.pbrt

scene = piRender(thisR, 'render type', 'radiance');

Docker container vistalab/pbrt-v3-spectral:latest Docker command docker run -ti --rm --workdir="/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene" --volume="/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene":"/Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene" vistalab/pbrt-v3-spectral:latest pbrt --outfile /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/renderings/SimpleScene.dat /Users/zhenyi/git\_repo/dev/iset3d/local/SimpleScene/SimpleScene.pbrt \*\*\* Rendering time for SimpleScene: 3.6 sec \*\*\* Reading image h=150 x w=200 x 31 spectral planes.

scene = sceneSet(scene, 'name', 'Change ceiling to mirror');

sceneWindow(scene);

![](https://user-images.githubusercontent.com/5490412/137416570-ce503a25-f426-4c4d-85ce-92fcbafbcc1a.png)

## **Set material spectral reflectance**

We can also specify the color using a spectral reflectance function

% This is still the ceiling

assetName = '001\_mirror\_O';

% Set the spectral reflectance of the matte material to the reflectance of

% the 10th chip in the MCC. It is very red.

wave = 400:10:700;

mccRefs = ieReadSpectra('macbethChart', wave);

thisRef = mccRefs(:, 10);

ieNewGraphWin;

plotReflectance(wave,thisRef);

redName = 'newMatte';

redMaterial = piMaterialCreate(redName, 'type', 'matte');

thisR.set('material', 'add', redMaterial);

% Convert the reflectance to the PBRT spd format. It is (wave, value) ...

spdRef = piMaterialCreateSPD(wave, thisRef);

% Store the spd reflectance as the diffuse reflectance of the newMatte

% material

thisR.set('material', redName, 'kd value', spdRef);

% Assign the material to the asset

thisR.set('asset', assetName, 'material name', redName);

% Render

piWrite(thisR);

\[scene, res\] = piRender(thisR, 'render type', 'radiance');

scene = sceneSet(scene, 'name', 'Board with spectral reflectance');

sceneWindow(scene);

sceneSet(scene, 'render flag', 'hdr');

## **Delete unused material**

The blue guy never wants to be blue any more.

thisR.get('materials print');

% Delete uber\_blue material

deleteName = 'uber\_blue';

thisR.set('material', 'delete', deleteName);

% Check it's really deleted.

disp('uber\_blue is deleted.')

thisR.get('material print');