The example scripts described here follow the same basic format but change the rendering parameters. The scripts use the relatively small teapot-area-light data that are kept in the pbrt2ISET repository.

    s_piReadRender - renders using a pinhole, generating an ISET scene
    s_piReadRenderLens - renders with a lens and autofocus, generating an ISET optical image
    s_piReadRenderLF - add a microlens array on the sensor for dual pixel autofocus or a light field camera
    s_piReadRenderLLookAt - change the camera position and lookat direction

We are starting to place additional PBRT scenes on a Cloud site that can be accessed using the function **piFetchPBRT**.  An example based on the relatively large sanmiguel scene is explained in the [Cloud data examples](Cloud-data-examples) page.

## Examples

All of the examples begin by initializing ISET and configuring the Docker environment.  Then, they read the scene PBRT file.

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

### Pinhole example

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
### Lens example
We insert a lens and return an optical image by specifying a "realistic" camera type and the name of a lens file.  The default lens is a double gauss lens file with 12.5 mm focal length; other lenses are defined in data/lens.  

This is how we modify the recipe to use a lens.
```
%% Modify the recipe, thisR, to adjust the rendering
thisR.set('camera','realistic');
thisR.set('aperture',2);  % The number of rays should go up with the aperture 
thisR.set('film resolution',256);
thisR.set('rays per pixel',128);
```
We use autofocus to set up the camera distance
```
% We need to move the camera far enough away so we get a decent view.
objDist = thisR.get('object distance');
thisR.set('object distance',3.5*objDist);
thisR.set('autofocus',true);
```
Then we write out the new PBRT file, run the docker command, and show the result in an ISET window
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

### Light field example
To create a light field camera, we adjust the recipe this way.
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
Then run write the file, run the docker container, and show as above.

### Camera position and direction
To adjust the position of the camera or the direction that it is looking towards, we vary the lookAt variable.  This type of code can be used to create a stereo pair.
  
```
%%  Make an image with a camera positioned adjacent to the original
% This is the original
lookAt = thisR.get('lookAt');

% We reset the camera position using the 'from' variable
thisR.set('from',lookAt.from + [1 0 0]);
```






