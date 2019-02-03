
The **iset3d** repository contains methods to render PBRT files into **isetcam** (or **isetbio**) scenes and optical images.  This is an example of a rendered image using these methods.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene.png" width="500" height="281">
</p>

We assume that **iset3d** will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

The **iset3d** functions read a PBRT scene file, parsing its contents into a Matlab class we call a **recipe**.  The recipe defines the critical properties that must be known to render the PBRT scene file.  The default settings for the recipe are returned when the user reads the PBRT scene file (**piRead**). The user can adjust the default recipe properties (**recipe.set()**) to modify how the scene will be rendered. The adjusted recipe writes out a new PBRT scene file with the modified parameters (**piWrite**). 

A specialized docker image (vistalab/pbrt-vXX-spectral) renders the modified PBRT file (**piRender**). When the recipe specifies pinhole optics, the rendered output is the scene spectral radiance.  If the recipe specifies a lens, then the rendered output is the spectral irradiance at the surface of the sensor (film). The radiance and irradiance formats are the ones used by ISETBio and ISETCam (scene and optical image). 

We use the name space pi<> for the functions in this repository to refer to **p**brt and **i**set. (The previous name of this repository was pbrt2iset).

The main criteria we apply in developing code for this toolbox are (a) to provide functionality and (b) to write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

### Current status

We consider PBRT Version 3 to be the default; at various places it is possible to use Version 2  but this is legacy and headed towards deprecation. 

We have been developing a tools to store computer graphics assets used by ISET3d in the Flywheel database ('stanfordlabs'). For certain cases, in particular Zhenyi Liu's work on creating complex driving scenes, we rely on interacting with Flywheel through the [**scitran**](https://github.com/vistalab/scitran/wiki) repository.



