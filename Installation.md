The **pbrt2ISET** tools require that you be able to run docker commands on your computer.  We are also enabling methods to use Matlab commands in this toolbox to run the docker commands on a Google Cloud Platform kubernetes (k8s) cluster. 

## Docker
Please install [docker](https://docs.docker.com/).

## Matlab toolboxes
We think we only rely on Matlab's image processing toolbox.

## Special toolboxes 

### ISET and ISETBIO
We use **pbrt2ISET** with ISET (for engineers working with cameras) or [ISETBIO](https://github.com/isetbio/isetbio/wiki) (for scientists and engineers working with human vision). [ISETBIO](https://github.com/isetbio/isetbio/wiki) is freely available for download.  ISET is available through [ImageVal](http://www.imageval.com/) for corporate users, or by contacting either Brian Wandell or Joyce Farrell for university research and teaching groups. 

### Remote Data Toolbox
The [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox/wiki) is used to store large data files that are not appropriate for inclusion in the pbrt2ISET github repository.  Most people will only need to use these two functions to download the files we are storing on the cloud.

    piPBRTList;     % Returns the list of current scene names
    piPBRTFetch("sceneName")

### Lightfield Toolbox

Donald Dansereau has written a very useful [Lightfield Toolbox for Matlab](https://github.com/doda42/LFToolbox).  We are organizing our data to take advantage of Donald's work, and we typically clone his repository into the external/ directory.  We suggest that you use Donald's directory rather than the one posted by [Hazirbas](https://github.com/hazirbas).
