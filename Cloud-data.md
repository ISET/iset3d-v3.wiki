We use the [RemoteDataToolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) to store and retrieve PBRT scene files and their associated data.  These data sets are too large and generally inappropriate for storage on github.

## Fetching PBRT scenes
To fetch the data, install the [RemoteDataToolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) and add it to your path. You do not need an account (the site is open for download).

To list the zip files that are on the remote site create an RdtClient object, list the zip files. For example, in the early days we had only a few scene files and the listing looked like this
```
rdt = RdtClient('isetbio');
rdt.crp('/resources/scenes/pbrt');
rdt.listArtifacts('print',true);

  -- Artifacts in Current remote path [ /resources/scenes/pbrt/ ]---


***
6 artifacts 
***
           ID           Type             RemPath        
    ________________    _____    _______________________

    'ChessSet'          'zip'    'resources/scenes/pbrt'
    'NumbersAtDepth'    'zip'    'resources/scenes/pbrt'
    'SlantedBar'        'zip'    'resources/scenes/pbrt'
    'sanmiguel'         'zip'    'resources/scenes/pbrt'
    'teapot-area'       'zip'    'resources/scenes/pbrt'
    'whiteScene'        'zip'    'resources/scenes/pbrt'

```
You can download a particular file, say the ChessSet, using this command
```
piPBRTFetch('ChessSet','deletezip',true)
```
This command downloads the ChessSet zip file to your local drive in piRootPath/data. It unzips the file.  The 'deletezip' argument removes the zip file.  Otherwise, the zip file is left in place.

## Pushing PBRT scenes
To push data, you need to have credentials on the remote site.  These can be obtained only from David Brainard.


