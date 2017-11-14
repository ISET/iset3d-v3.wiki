We use the RemoteDataToolbox to download scenes from a collection we are building on the cloud. We describe how to download and render here.

The collection will be expanded.  But we expect the basic ideas to be the same.

This week we will document how to find the files that are on the cloud (only about 4 are there at the moment, including the sanmiguel scene).  

We will illustrate this function with something more interesting than the white scene.

```
% Specify the file, download it, and name the scene file and the directory containing it
[fnameZIP, artifact] = piFetchPBRT('whiteScene');
[p,n,e] = fileparts(fnameZIP);
dname = fullfile(p,n); fname = [n,'.pbrt'];

% Specify the PBRT scene file, which is inside the directory
pbrtFile = fullfile(dname,fname);

% Read the recipe from the pbrt scene file
thisR = piRead(pbrtFile);

% Render the results to the piRootPath/local output directory
thisR.outputFile = fullfile(piRootPath,'local',fname); 
scene = piRender(thisR);

% View it
vcAddObject(scene); sceneWindow;
```

You can download the complex sanmiguel scene and run s_sanmiguel.m.

```
% By default, this places the data in piRootPath/data
[fnameZIP, artifact] = piFetchPBRT('sanmiguel');

% Assumes the scene pbrt file is in piRootPath/data
s_sanmiguel;
```

