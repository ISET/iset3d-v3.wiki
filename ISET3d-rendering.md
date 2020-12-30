* t_piIntro_fisheyelens
* t_piCamera

***

The **piWrite** and **piRender** commands are often executed together.  The piWrite(thisR) command parses the information in the recipe and writes out all of the files needed to render.  By default these files are written in the user's ISET3d local directory.  The piRender(thisR) command invokes the Docker container that runs PBRT on the files in the user's ISET3d local directory.  The piRender command returns an ISETCam (ISETBio) struct or different types of metadata.

Any PBRT file and its auxiliary information, arranged in the proper directory structure, can be rendered by a **piRender** command. But not all PBRT files are equal (yet).  At this time, we cannot parse arbitrary PBRT text files to label the assets and materials in the recipe. So editing those files in ISET3d is limited.  Even so we copy the scene and its related files and use *piRender* to create scene radiance or irradiance images.  We are working on expanding the set of PBRT files we can parse.

This is a quick overview of how piRender command returns different types of radiance, irradiance, or metadata.  More information is provided in the [Rendering](Rendering) section of the wiki.

### Radiance

Here is an example of a chess set that we found online.  We read it and by default set the camera to a 'perspective', which means a pinhole camera.  
```
thisR = piRecipeDefault('scene name','chessSet');
thisR.set('film resolution',[300 200]);
thisR.set('rays per pixel',64);   % Number of rays set the quality.
>> thisR.get('camera')

ans = 

  struct with fields:

       type: 'Camera'
    subtype: 'perspective'
        fov: [1×1 struct]
```

The basic **piWrite** followed by **piRender** produces this scene.

```
piWrite(thisR); 
scene = piRender(thisR);
sceneWindow(scene);
```

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/chessSetScene.png" width="450" height="300">
</p>

Called this way, the piRender returns a scene along with its depth map.  You can plot the depth map from the 'Plot' pulldown in the scene window or by running `scenePlot(scene,'depth map');`

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/depthMap.png" width="400" height="300">
</p>

There are a number of ways to call piRender, and it will return different quantities. These include the default ('both') for radiance and depth.  In addition you can specify different types of pixel level labels.
```
piRender(thisR,'render type','radiance only')
piRender(thisR,'render type','both')
piRender(thisR,'render type','illuminant only')
piRender(thisR,'render type','illuminant')
```
Here is a means of label the materials

```
material = piRender(thisR,'render type','material');
ieNewGraphWin;
imagesc(material); colormap(hsv); axis image
```

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/material.png" width="400" height="300">
</p>

## Irradiance 
When you add a lens to the render recipe, the returned value describes the light falling on the sensor after passing through the lens.  This is the spectral irradiance at the sensor.

There are many types of lenses, and even an entire repository devoted to creating, analyzing and editing lenses (isetlens).

Here is how we render the chess set scene with a fisheye lens.

```
lensfile = 'fisheye.87deg.6.0mm.json';
thisR.camera = piCameraCreate('omni','lensFile',lensfile);
thisR.set('focus distance',0.45);
thisR.set('film diagonal',10);
thisR.set('aperture diameter',3);
piWrite(thisR,'create materials',true);

oi = piRender(thisR,'render type','radiance');
oiWindow(oi);
oiSet(oi,'render flag','hdr');
```

An array of different lenses are available in the data/lens directory.  Many lens parameters can be set using the thisR.set() commands.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/chessSetFisheye.png" width="550" height="350">
</p>


### Stereo

You can also move the camera around.  This illustrates how to generate a stereo pair.

```
thisR = piRecipeDefault('scene name','SimpleScene');

% Modify it here
thisR.set('film resolution',[200 150]);
thisR.set('rays per pixel',64);
thisR.set('fov',45);
thisR.set('nbounces',5);

% Instead of perspective (pinhole) let's put in a camera lens
lensname = 'dgauss.22deg.12.5mm.json';
c = piCameraCreate('omni','lens file',lensname);
thisR.set('camera',c);
thisR.set('fov',35);

%% Look at the blue stick figure
blueStick = thisR.get('asset','figure_3m_O','world position');
to   = thisR.set('to',blueStick);

piWrite(thisR); oi = piRender(thisR);
oiWindow(oi);
oiSet(oi,'render flag','hdr');

% Move the camera to the left
from = thisR.get('from');
thisR.set('from',from + [0.1 0 0]);
piWrite(thisR); oi = piRender(thisR);
oiWindow(oi);
```