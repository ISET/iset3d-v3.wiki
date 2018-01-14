## Read and write
The pbrt2iset logical flow is (a) read in the PBRT scene and its auxiliary files, (b) specify the rendering parameters, and (c) write out the PBRT scene with adjusted parameters into a directory that will be mounted and rendered by the docker container. 

Computationally, the piRead function reads the PBRT scene and returns the rendering recipe.  The piWrite function writes the modified file into the directory that will be mounted by the docker image.


