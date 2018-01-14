* [Cloud data](Cloud-data) - PBRT scene files stored on the remote server
* [Cloud computing](Cloud-compute) - Using kubernetes to compute at scale
***

### Cloud data

We use the [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox) to download scenes from the cloud. You will have to add that toolbox to your path before running these examples.

This is a Chess Set pbrt scene we like.  You can download the PBRT scene into your data folder with this command

    piFetchPBRT('ChessSet');

The data come down as a zip file, the routine unzips the file but leaves the zip file by default.  If you want the zip file to be deleted automatically use

    piFetchPBRT('ChessSet','deletezip',true);

You can run the script s_ChessSet.m to render one version of the chess set scene.

To see a current list of the files on the remote data site, use this Remote Data Toolbox code

```
rdt = RdtClient('isetbio');
rdt.crp('/resources/scenes/pbrt');
rdt.listArtifacts('print',true);
```
