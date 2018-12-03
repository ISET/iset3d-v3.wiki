The **iset3d** tools require that you be able to run docker commands on your computer.  We are also enabling methods to use Matlab commands in this toolbox to run the docker commands on a Google Cloud Platform kubernetes (k8s) cluster. 

We think we only rely on Matlab's image processing toolbox.

## Required 

### Docker
Please install [docker](https://docs.docker.com/).

### ISETCam or ISETBio
We use **ISET3d** with **ISETCam** (for engineers working with cameras) or **ISETBio** (for scientists and engineers working with human vision). 

* **ISETCam** is downloaded using: ```git clone http://github.com/ISET/isetcam.git```
* **ISETBio** is downloaded using: ```git clone https://github.com/isetbio/isetbio.git```

Some scripts require one or the other, and will not run with both.  In that case, you can use the utility ieCamOrBio to determine which is on the path.

### JSONio
The Remote Data Toolbox and possibly other portions of the code use Guillaume Flandin's code to read and write JSON files (JSONio).  You can install this toolbox using

    git clone https://github.com/gllmflndn/JSONio

## Optional 
    
### Remote Data Toolbox (optional)

The [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) is used to store large data files that are not appropriate for inclusion in the ISET3d or ISETCam github repositories.  Most people will only need to use these two functions to download files stored on the cloud.

    piPBRTList;     % Returns the list of current scene names
    piPBRTFetch("sceneName")

### Scientific Transparency Toolbox

The [scitran](https://github.com/vistalab/scitran) toolbox and its [wiki](https://github.com/vistalab/scitran/wiki) may be useful for managing our graphics assets.  To use scitran with these assets you must have permission on the stanfordlabs site. 

We require using at least Version 4.3.2 of the Flywheel Add-On toolbox with scitran.  You can check your version with the command

    stFlywheelSDK('exist')

See the [scitran wiki page](https://github.com/vistalab/scitran/wiki) for installation instructions.

### Lightfield Toolbox

Donald Dansereau has written a very useful [Lightfield Toolbox for Matlab](https://github.com/doda42/LFToolbox).  We are organizing our data to take advantage of Donald's work, and we typically clone his repository into the external/ directory.  We suggest that you use Donald's directory rather than the one placed on github by [Hazirbas](https://github.com/hazirbas).
