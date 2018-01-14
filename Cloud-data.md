We use the [RemoteDataToolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) to store and retrieve PBRT scene files and their associated data.  These data sets are too large to store in the github repository.

To use the PBRT scene data on our site, install the [RemoteDataToolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) and add it to your path. You do not need an account (the site is open for download).

## Fetching PBRT scenes
You can list the zip files that are available on the remote site by creating an RdtClient object, changing to the proper remote directory, and then listing the files. For example, in the early days we had only a few scene files and the listing looked like this
```
rdt = RdtClient('isetbio');          % The remote data site
rdt.crp('/resources/scenes/pbrt');   % Where we keep the zip files
rdt.listArtifacts('print',true);     % The list method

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
You can download a particular zip file, say the ChessSet, using this command
```
piPBRTFetch('ChessSet','deletezip',true)
```
This function downloads the ChessSet.zip file to your local drive in piRootPath/data. It also unzips the file. The 'deletezip' argument removes the zip file.  Otherwise, the zip file is left in place.

## Pushing PBRT scenes
To push data, you need to have credentials on the remote site.  These can be obtained only from David Brainard.


