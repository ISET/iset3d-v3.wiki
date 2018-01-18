**s_piReadRenderLF** - add a microlens array on the sensor for dual pixel autofocus or a light field camera

***

### Light field camera parameters

These notes will be completed in the next few days.  We hope.

The camera becomes a light field camera when you specify two additional parameters,

    thisR.set('n microlens',[128 128]);
    thisR.set('n subpixels',[7, 7]);

These parameters specify how many microlenses (or pinholes) are present in the microlens array near the sensor surface and the number of pixels that are imaged through each microlens (or pinhole).  This effectively sets the spatial sampling of the sensor irradiance.  In addition, these two quantities determine the spacing between the microlens array and the sensor plane.

    thisR.set('microlens',1);   % Determines whether we are simulating a pinhole or lens

The microlens f/# is always chosen to bring the image into focus on the sensor/film plane?  Or maybe it is hard coded, and the distance between the sensor and microlens is set to bring the microlens into focus.

Also, what's up with the pinhole?  How does that determine the amount of light that passes through?

### Light field example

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
We modify the recipe to use a light field camera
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

Using ISET we model an RGB Bayer sensor with a pixel size matched to the light field irradiance to compute the sensor voltages.

<p align="center">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/teapotLFSensor.png" width="350" height="350">
</p>

The script further image processes the data to produce a light field structure that can be manipulated using Don Dansereau's Lightfield Toolbox.