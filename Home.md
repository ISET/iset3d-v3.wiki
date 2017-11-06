
The **pbrt2ISET** repository is renders PBRT files into ISET scenes and optical images. The code is simpler than RenderToolbox4. Having a simple subset of the processing stream seemed important to us for some experiments and processing experiments.  

The functions in **pbrt2ISET** read the PBRT scene file, parsing its contents into an object that defines the critical elements of the PBRT scene file (**piRead**).  This function returns an object we call a 'recipe'. The user can set the recipe object properties to adjust how the scene will be rendered. The data are written (**piWrite**) to a directory, and the pbrt-v2-spectral docker image is invoked (**piRender**).

Three scripts illustrate the process

    s_piReadRender - renders using pinhole optics and generate an ISET scene
    s_piReadRenderLens - adds a lens file and focuses, generating an ISET optical image
    s_piReadRenderLF - add a microlens array generating an optical image for a light field camera.

### Conceptual overview

The basic processing begins by initializing the Docker and ISET systems

```
%% Set up ISET and Docker
ieInit;
if ~piDockerExists, piDockerConfig; end
```

We expect that the PBRT scene and its related files are curated into a directory three has a main scene file (<fname>.pbrt) and several directories (geometry, brdfs, textures, spds). These directories contain necessary auxiliary data for the PBRT rendering. Some simple examples are contained in the directory data/teapot-area and data/bunny.  We read the scene file and parse it into a recipe, called thisR in the snippet below

```
%% Specify the pbrt scene file and its dependencies
fname = fullfile(piRootPath,'data','teapot-area','teapot-area-light.pbrt');
if ~exist(fname,'file'), error('File not found'); end
thisR = piRead(fname);
```

The recipe parameters can be set in various ways, explained elsewhere.

Then the recipe and the piWrite() function are used to copy the data into a directory that will be mounted by the Docker image.  If the recipe includes a lens, the return is an optical image (see s_piReadRenderLens.m).  If a pinhole camera is used, as in this case the return is an ISET scene.

```
%% Set up Docker 

% Docker will mount the volume specified by the working directory
workingDirectory = fullfile(piRootPath,'local');

% We copy the pbrt scene directory to the working directory
[p,n,e] = fileparts(fname); 
copyfile(p,workingDirectory);

% Now write out the edited pbrt scene file, based on thisR, to the working
% directory.
oname = fullfile(workingDirectory,[n,e]);
piWrite(thisR, oname, 'overwrite', true);
```

The data are rendered using the docker image for pbrt-v2-spectra. 
```
%% Render with the Docker container
scene = piRender(oname);

% Show it in ISET
vcAddObject(scene); sceneWindow; sceneSet(scene,'gamma',0.5);  
```

## Notes

### Relationship to RenderToolbox4

The RenderToolbox4 has much more generality, starting with its ability to use OBJ and MTL files.  These can be imported using the mexximp tools, and the parameters modified and through a range of values to create Conditions files and Mapping files.  These are written out to produce a sequence of PBRT or Mitsuba renderings.  That process is much more complicated and requires deeper understanding than this pbrt2ISET toolbox.

The simplifications are that we (a) begin with PBRT-V2 scene files, and (b) don't concern ourselves with the Conditions and Mappings, and (c) only use PBRT. 

We do plan to use RenderToolbox4 to produce PBRT example data sets that can be used here.

### PBRT V3

We plan to move to PBRT V3, but this will take a couple of months.

### Cloud computing

We are creating tools to do this processing in Alibaba-Cloud and Google-Cloud. That work is underway in the cloud branch of the RenderToolbox4 repository.  It will be extracted from there into a separate repository.



