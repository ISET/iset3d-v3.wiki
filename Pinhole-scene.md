**s_piReadRender** - renders using a pinhole, generating an ISET scene.  Runs in about 10 sec on a Macbook pro.

### Pinhole example

This script converts the PBRT scene using pinhole optics, effectively producing an ISET scene.  If the scene is far away, or largely confined to a narrow plane, then you can use ISET optical image methods to convert the scene to an optical image.

The s_piReadRender script is based on the teapot-area-light pbrt scene file.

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

At this point, the recipe is in thisR.  We may manipulate the parameters, write out the modified data into the docker working directory, and render.

In this case, we use the defaults.  The camera model is the pinhole with a particular thisR.lookAt.  All we do is write out the information into a local directory that the docker container will mount, and then render.

```
% Write out the pbrt scene file, based on thisR.  The working directory is the directory where we
% set up the outputFile.
[p,n,e] = fileparts(fname); 
thisR.set('outputFile',fullfile(piRootPath,'local',[n,e]));

%% Recipe modifications would take place here
% None needed for the pinhole case. 
piWrite(thisR);

%% Render with the Docker container
scene = piRender(thisR);

% Show it in ISET
vcAddObject(scene); sceneWindow; sceneSet(scene,'gamma',0.5);   
```

The ISET scene output window is this

![Teapot Scene](https://github.com/RenderToolbox/pbrt2ISET/wiki/images/teapotScene.png)
