The **iset3d** tools have several dependencies that are explained here.  In terms of Matlab, we think we only rely on Matlab's image processing toolbox.

## Required 

### Docker
You must be able to run docker commands on your computer. 

[Docker installation instructions are here](https://docs.docker.com/).

The tutorial ISET3d scrips should automatically pull the correct docker container, as long as you have Docker installed and running on your machine. 

We are now relying PBRT version 3 as the default.  The modified docker containers that we use can be downloaded from dockhub directly using the following command:

    docker pull vistalab/pbrt-v3-spectral

If you are working in the older way with Flywheel, you need this Docker container

    docker pull vistalab/pbrt-v3-spectral:flywheel

We are developing a newer version that allows more flexibility for working with Flywheel.  This one will become the flywheel version after we are done testing.

    docker pull vistalab/pbrt-v3-spectral:flywheel-dev

**Note**: Increase the resources available to Docker Engine when rendering a larger (or high resolution) scene.
      (Preferences -> Advanced -> Memory)
### ISETCam or ISETBio
We use **ISET3d** with **ISETCam** (for engineers working with cameras) or **ISETBio** (for scientists and engineers working with human vision). 

* **ISETCam** is downloaded using: ```git clone http://github.com/ISET/isetcam.git```
* **ISETBio** is downloaded using: ```git clone https://github.com/isetbio/isetbio.git```

Some scripts require one or the other, and will not run with both.  In that case, use _ieCamOrBio_ to determine which is on your path.

### JSONio
The Remote Data Toolbox and possibly other portions of the code use Guillaume Flandin's code to read and write JSON files (JSONio).  You can install this toolbox using

    git clone https://github.com/gllmflndn/JSONio

## Optional 
    
### Remote Data Toolbox (optional)

The [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) is used to store large data files that are not appropriate for inclusion in the ISET3d or ISETCam github repositories. Most people will only need to use these two functions to download files stored on the cloud. 

    piPBRTList;     % Returns the list of current scene names
    piPBRTFetch("sceneName")

The Remote Data Toolbox requires Java JDK/JRE to be installed. The most recent version does not seem to work with the version of Gradle used with the toolbox. If you run into gradle errors, try uninstalling your current version of JDK/JRE and install [version 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

### Scientific Transparency Toolbox

The [scitran](https://github.com/vistalab/scitran) toolbox and its [wiki](https://github.com/vistalab/scitran/wiki) may be useful for managing our graphics assets.  To use scitran with these assets you must have permission on the stanfordlabs site. 

See the [scitran wiki page](https://github.com/vistalab/scitran/wiki/Installation) for installation instructions.

### Lightfield Toolbox

Donald Dansereau has written a very useful [Lightfield Toolbox for Matlab](https://github.com/doda42/LFToolbox).  We are organizing our data to take advantage of Donald's work, and we typically clone his repository into the external/ directory.  We suggest that you use Donald's directory rather than the one placed on github by [Hazirbas](https://github.com/hazirbas).
