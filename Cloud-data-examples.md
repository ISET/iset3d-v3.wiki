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

If you would like to try this, you can download the sanmiguel scene and run the script s_sanmiguel.m

```
rdt = RdtClient('isetbio');               % Open the connection
 a = rdt.searchArtifacts('sanmiguel');     % Root name of the artifact

 % Where you put the file and how you set it up is your choice. 
 destinationFolder = fullfile(piRootPath,'local');
 rdt.readArtifact(a,'destinationFolder',destinationFolder);
 fnameZIP = fullfile(destinationFolder,'sanmiguel.zip'); 
 unzip(fnameZIP);

 %  Make the fname below consistent with what you did above.  Might be this.
 fname = fullfile(destinationFolder,'sanmiguel','sanmiguel.pbrt'); 
```

Sanmiguel example.  whiteScene example.  Anything else?