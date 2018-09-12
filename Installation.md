The **iset3d** tools require that you be able to run docker commands on your computer.  We are also enabling methods to use Matlab commands in this toolbox to run the docker commands on a Google Cloud Platform kubernetes (k8s) cluster. 

## Required 

### Docker
Please install [docker](https://docs.docker.com/).

### ISETCAM or ISETBIO
We use **iset3d** with **isetcam** (for engineers working with cameras) or **isetbio** (for scientists and engineers working with human vision). 

* **isetcam** is downloaded using: ```git clone http://github.com/ISET/isetcam.git```
* **isetbio** is downloaded using: ```git clone https://github.com/isetbio/isetbio.git```

### JSONIO
The Remote Data Toolbox and possibly other portions of the code use Guillaume Flandin's code to read and write JSON files (JSONio).  You can install this toolbox using

    git clone https://github.com/gllmflndn/JSONio

### Matlab toolboxes
We think we only rely on Matlab's image processing toolbox.

## Optional 
    
### Remote Data Toolbox (optional)

The [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) is used to store large data files that are not appropriate for inclusion in the pbrt2ISET github repository.  Most people will only need to use these two functions to download files stored on the cloud.

    piPBRTList;     % Returns the list of current scene names
    piPBRTFetch("sceneName")

### Scientific Transparency Toolbox

The [scitran](https://github.com/vistalab/scitran) toolbox and its [wiki](https://github.com/vistalab/scitran/wiki) may be useful for managing our assets.

### Lightfield Toolbox

Donald Dansereau has written a very useful [Lightfield Toolbox for Matlab](https://github.com/doda42/LFToolbox).  We are organizing our data to take advantage of Donald's work, and we typically clone his repository into the external/ directory.  We suggest that you use Donald's directory rather than the one placed on github by [Hazirbas](https://github.com/hazirbas).
