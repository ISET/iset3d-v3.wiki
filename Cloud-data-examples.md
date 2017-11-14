We use the [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox) to download scenes from the cloud. You will have to add that toolbox to your path before running these examples.

This is a small calibration scene (white) that we download manually.

```
% Specify the scene name, download it, and render it
% By default, the download is to piRootPath/data
[fnameZIP, artifact] = piFetchPBRT('whiteScene');
[p,n,e] = fileparts(fnameZIP);
dname = fullfile(p,n); fname = [n,'.pbrt'];

% Read the recipe from the pbrt scene file, 
% which is contained inside a directory of the same name
thisR = piRead(fullfile(dname,fname));

% Render the output to the piRootPath/local output directory
thisR.outputFile = fullfile(piRootPath,'local',fname); 
scene = piRender(thisR);

% View it
vcAddObject(scene); sceneWindow;
```

You can download the complex sanmiguel scene and run s_sanmiguel.m.

```
% By default, this places the data in piRootPath/data.  
% You could set the 'deletezip', true parameter.
[fnameZIP, artifact] = piFetchPBRT('sanmiguel');

% Assumes the scene pbrt file is in piRootPath/data
% And places the output in piRootPath/local
s_sanmiguel;
```

