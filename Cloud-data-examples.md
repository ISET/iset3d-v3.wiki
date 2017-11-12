We use the RemoteDataToolbox to download scenes from a collection we are building on the cloud. We describe how to download and render here.

The collection will be expanded.  But we expect the basic ideas to be the same.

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


Sanmiguel example.  whiteScene example.  Anything else?