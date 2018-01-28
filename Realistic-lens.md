* **s_piReadRenderLens** - renders with a lens and autofocus, generating an ISET optical image
* [Lens file format](lens-description) 

***
To render with a realistic lens, we initialize ISET, Docker, and load the teapot-area data into a recipe.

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
#### Add the lens specification
Then, we insert a lens by specifying a "realistic" camera type.  The default lens is a double gauss lens file with 12.5 mm focal length; other lenses are defined in [data/lens](https://github.com/RenderToolbox/pbrt2ISET/tree/master/data/lens).  That directory includes both lens files and information about how their focal length varies with object distance.

```
%% Modify the recipe, thisR, to adjust the rendering
thisR.set('camera','realistic');
thisR.set('aperture',2);  % The number of rays should go up with the aperture 
thisR.set('film resolution',256);
thisR.set('rays per pixel',128);
```
#### Set the focus
We use autofocus to set up the camera distance
```
% We need to move the camera far enough away so we get a decent view.
objDist = thisR.get('object distance');
thisR.set('object distance',3.5*objDist);
thisR.set('autofocus',true);
```
#### Render
We write out the new PBRT file, run the docker command, and show the result.  The data returned describe the irradiance at the sensor surface, which ISET calls an optical image (oi). 
```
%% Set up Docker directory
[p,n,e] = fileparts(fname); 
thisR.set('outputFile',fullfile(piRootPath,'local',[n,e]));
piWrite(thisR);

%% Render the output file with the Docker container
oi = piRender(thisR,'meanilluminance',10,'renderType','both');

% Show it in ISET
vcAddObject(oi); oiWindow; oiSet(oi,'gamma',0.5);   
```
The ISET optics image (oi) output window showing the sensor irradiance is this

![Teapot sensor irradiance](https://github.com/RenderToolbox/pbrt2ISET/wiki/images/teapotLens.png)