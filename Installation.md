The **ISET3d** toolbox dependencies are described here.  

N.B. We have started an installation for [ISET3D-V4](ISET3d-V4).  We expect to transition around February, 2022.

# Required 

### Matlab

ISET3d relies on Matlab's image processing toolbox and signal processiing toolbox.

### Docker
To render, you must be able to run docker commands on your computer. 

[Docker installation instructions are here](https://docs.docker.com/).

The tutorial ISET3d scripts automatically pull the correct docker container, as long as you have Docker installed and running on your machine. We are now relying PBRT version 3 as the default.  The Docker containers that we use can be downloaded from dockhub directly using the following command:

    docker pull vistalab/pbrt-v3-spectral

**Note**: Increase the resources available to Docker Engine when rendering a larger (or high resolution) scene.
      (Preferences -> Advanced -> Memory)

### ISETCam or ISETBio
We use **ISET3d** with **ISETCam** (for engineers working with cameras) or **ISETBio** (for scientists and engineers working with human vision). 

* **ISETCam** is downloaded using: ```git clone http://github.com/ISET/isetcam.git```
* **ISETBio** is downloaded using: ```git clone https://github.com/isetbio/isetbio.git```

ISET3d will not run when both are on your path. You can determine which is on your path using the ISET3d routine _ieCamOrBio_.

### JSONio
The Remote Data Toolbox and possibly other portions of the code use Guillaume Flandin's code to read and write JSON files (JSONio).  You can install this toolbox using

    git clone https://github.com/gllmflndn/JSONio

# Optional 

### ISETLens
The [ISETLens](https://github.com/ISET/isetlens/wiki) toolbox is used from time-to-time in ISET3d to visualize and edit lenses. The toolbox is not used often or required for most things. But it is often useful for understanding.

### Lightfield Toolbox

Donald Dansereau has written a very useful [Lightfield Toolbox for Matlab](https://github.com/doda42/LFToolbox).  We are organizing our data to take advantage of Donald's work, and we typically clone his repository into the external/ directory.  We suggest that you use Donald's directory rather than the one placed on github by [Hazirbas](https://github.com/hazirbas).

