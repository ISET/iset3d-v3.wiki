**s_piReadRenderLF** - Script illustrating how to build a light field camera simulation

***

### Light field camera parameters

(These notes will be completed in the next few days.  We hope.)

To create a light field camera specify these additional parameters,

    thisR.set('n microlens',[128 128]);
    thisR.set('n subpixels',[7, 7]);

The 'n microlens' specify the number of row/col microlenses (or pinholes) in the microlens array.  The 'n subpixels' specifies the the number of pixels illuminated by each microlens (or pinhole). Together, these parameters set the spatial sampling of the spectral irradiance.  

It is possible to simulate a pinhole or a microlens by setting this parameter.

    thisR.set('microlens',1);   % Determines whether we are simulating a pinhole or lens

The microlens f/# is set to bring the image into focus on the sensor/film plane, which is always XX mm behind the microlens array (we think).

### Example

As in the other examples, we initialize ISET, Docker, and load the teapot-area data into a recipe.

```
%% Set up ISET and Docker
ieInit;
if ~piDockerExists, piDockerConfig; end

% Read the scene pbrt file
% We organize the pbrt files with its includes (textures, brdfs, spds, geometry)
% in a single directory.
fname = fullfile(piRootPath,'data','teapot-area','teapot-area-light.pbrt');
if ~exist(fname,'file'), error('File not found'); end

% Read the main scene pbrt file.  Return it as a recipe
thisR = piRead(fname);
```
#### Set the light field camera
Specifying how many microlenses and the number of sub-pixels behind each microlens. (Ask OVT about this issue).
```
%% Modify the recipe for a light field camera
thisR.set('camera','light field');
thisR.set('n microlens',[128 128]);
thisR.set('n subpixels',[7, 7]);
thisR.set('microlens',1);   % Not sure about on or off
thisR.set('aperture',50);
thisR.set('rays per pixel',128);
thisR.set('light field film resolution',true);

% We need to move the camera far enough away so we get a decent focus.
thisR.set('object distance',35);   % I guess about 10 mm away because the scene is tiny
thisR.set('autofocus',true);
```
After writing the file and rendering, as in the other examples, we are returned an optical image of the irradiance at the sensor.  This image is simulated with the double gauss imaging lens, 128 x 128 microlenses, and 7x7 array under each microlens.

<p align="center">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/teapotLF.png" width="500" height="400">
</p>

### Sensor model

We set the ISET sensor to have a pixel size that is matched to the spatial resolution of the light field irradiance.  This produces an image like the one below, where we can see the shading of the pixels behind each of the microlenses. 
The example script performs some simple light field image processing by convergin the sensor data to the light field structure used in Don Dansereau's Lightfield Toolbox.

<p align="center">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/teapotLFSensor.png" width="447" height='499'>
</p>
