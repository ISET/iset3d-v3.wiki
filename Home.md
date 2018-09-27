
The **iset3d** repository contains methods to render PBRT files into **isetcam** (or **isetbio**) scenes and optical images.  This is an example of a rendered image using these methods.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene.png" width="500" height="281">
</p>

We assume that **iset3d** will be used as a toolbox (library) on the user's path; the project specific to the user will be in a separate repository. 

The **iset3d** functions read a PBRT scene file, parsing its contents into a 'recipe' object that defines the critical properties of the PBRT scene file (**piRead**).  The piRead function returns a rendering **recipe**.  The user adjusts the recipe properties (**recipe.set()**) to determine how the scene will be rendered. The adjusted recipe updates the PBRT file in a new output directory (**piWrite**). Our specialized docker image (vistalab/pbrt-vXX-spectral) renders the modified data (**piRender**).  We use the name space pi<> for the functions in this repository to refer to **p**brt and **i**set. (The previous name of this repository was pbrt2iset).

### Current status

The **iset3d** repository is still under active development. Critical development areas include functions that manipulate surface and lighting properties, new camera models, and bi-directional path tracing implementation for such models.  Even so, the main features are working. Shortly (by December 2018) we will tag a stable version. 

At present, we have code for PBRT Version 2 and Version 3. We consider the Version 2 to be legacy and headed towards deprecation. We anticipate that the main features of the toolbox will stabilize by Jan 1 of 2019. 

The main criteria we apply in developing code for this toolbox are (a) to provide functionality and (b) to write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

