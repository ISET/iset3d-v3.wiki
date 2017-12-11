

### Cloud compute
We currently have an interface in this repository that permits HB to upload his jobs and run them on a Kubernetes (k8s) cluster on GCP.

We started a separate repository, matlab2cloud, and this code will move there.  We will generalize the matlab 2 google cloud process to enable us to use it for various projects beyond PBRT.  Zhenyi Liu and Brian have started this, and we hope to have a first draft by January 1, 2018.

(We did an Alibaba Cloud implementation, but that was more challenging and we decided to set it aside for now).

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