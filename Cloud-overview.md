* [Cloud data](Cloud-data) - PBRT scene files stored on the remote server
* [Cloud computing](Cloud-compute) - Using kubernetes to compute at scale
***

### Cloud data via ieWebGet

Some common pbrt scenes (and other image assets) are stored on publically-accessible web servers. To make working with them easier, isetcam includes a wrapper function, ieWebGet, that knows how to find, download, and if needed unpack them into the data folder of iset3d (or of isetcam if appropriate). Most of our tutorials and scripts use this function already, so you can look at them for examples of pulling down scenes for yourself.

### Cloud data via Remote Data Toolbox

You can also use the [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox) to download scenes from the cloud. You will have to add that toolbox to your path to download data from our site.  The key functon for downloading data from that site is piPBRTFetch().  See [Cloud data](Cloud-data) for more detailed information.

### Cloud compute
We have an interface in this repository that permits HB to upload his jobs and run them on a Kubernetes (k8s) cluster on GCP.  We plan to use the more general repository that ZL has built, [isetcloud](https://github.com/iset/isetcloud/wiki).

That repository sets up the Google Compoute Platform (GCP) for any Wandell lab project. We have a running version, but it has not been extensively tested. We hope that repository will be of use to other Matlab users who want to use the GCP.  See Zhenyi if you are eager to try it and to help us debug.

