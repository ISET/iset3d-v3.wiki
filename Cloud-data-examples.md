We use the RemoteDataToolbox to download scenes from a collection we are building on the cloud. We describe how to download and render here.

The collection will be expanded.  But we expect the basic ideas to be the same.

This week we will document how to find the files that are on the cloud (only about 4 are there at the moment, including the sanmiguel scene).  

We will illustrate this function with something more interesting than the white scene.

```
 aName = 'whiteScene';
 [fnameZIP, artifact] = piFetchPBRT(aName);
 [p,n,e] = fileparts(fnameZIP); 
 pbrtFile = fullfile(p,n,[n,'.pbrt']);
 thisR = piRead(pbrtFile);
 thisR.outputFile = pbrtFile;
 scene = piRender(thisR);
 vcAddObject(scene); sceneWindow;
```

If you would like to try this, you can download the sanmiguel scene and run the script s_sanmiguel.m.  The base commands for doing this are:

```
aName = 'sanmiguel';
[fnameZIP, artifact] = piFetchPBRT(aName);
```

