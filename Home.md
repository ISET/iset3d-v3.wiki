
The **iset3d** repository contains methods to render PBRT files into ISET (or ISETBIO) scenes and optical images.  This is an example of the images we are rendering into ISET and ISETBIO scenes and optical images.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene.png" width="500" height="281">
</p>

We assume that **iset3d** and **isetcam** will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

The **iset3d** functions read a PBRT scene file, parsing its contents into a 'recipe' object that defines the critical elements of the PBRT scene file (**piRead**).  The user adjusts the recipe properties (**recipe.set()**) to determine how the PBRT scene will be rendered. The adjusted scene pbrt file is saved to a directory (**piWrite**) that the docker image (vistalab/pbrt-vXX-spectral) renders (**piRender**).  We use the name space pi<> for the functions in this repository to refer to pbrt and iset. (The previous name of this repository was pbrt2iset).

### Development cycle

We are using **iset3d** with the understanding that it will continue to evolve. Critical development areas include functions that manipulate surface and lighting properties, new camera models, and bi-directional path tracing implementation for such models.

While we use the code and the main features are working, not all features are thoroughly tested or associated with unit or system tests. Moreover, we have code for Version 2 and Version 3, and we consider the Version 2 to be legacy and headed towards deprecation. We anticipate that the main features of the toolbox will stabilize by Jan 1 of 2019. 

The main criteria we apply in developing code for this toolbox are (a) to provide functionality and (b) to write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

The sidebar at the right describes how the installation and provides some guidance about starting to use the repository.





