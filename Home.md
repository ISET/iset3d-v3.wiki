
The **iset3d** repository contains methods to render PBRT files into **isetcam** (or **isetbio**) scenes and optical images.  This is an example of a rendered image using these methods.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene.png" width="500" height="281">
</p>

We assume that **iset3d** will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

The **iset3d** functions read a PBRT scene file, parsing its contents into a Matlab class we call a **recipe**.  The recipe defines the critical properties that must be known to render the PBRT scene file.  The default settings for the recipe are returned when the user reads the PBRT scene file (**piRead**). The user can adjust the default recipe properties (**recipe.set()**) to modify how the scene will be rendered. The adjusted recipe writes out a new PBRT scene file with the modified parameters (**piWrite**). 

The function **piRender** calls a docker image (**vistalab/pbrt-v3-spectral**) to renders the modified PBRT file. When the recipe specifies pinhole optics, piRender returns a scene spectral radiance.  If the recipe specifies a lens, then the pRender output is a spectral irradiance at the surface of the sensor (film). The radiance and irradiance formats are those used by ISETBio and ISETCam (scene and optical image). 

We use the name space pi<X> for functions in this repository. The two letters refer to **P**BRT and **I**SET. (The original name of this repository was pbrt2iset).

The main criteria we apply in developing code for this toolbox are (a) functionality and (b) writing the code so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

### Current status

We now use PBRT Version 3 as the default throughout ISET3d.  At various places it is possible to use Version 2, but this is legacy and headed towards deprecation. 

We are developing a tools to store computer graphics assets used by ISET3d in the Flywheel database ('stanfordlabs'). For certain cases, in particular Zhenyi Liu's work on creating complex driving scenes, we interact with the Flywheel database using the Matlab functions in the [**scitran**](https://github.com/vistalab/scitran/wiki) repository.  That part of the system requires that you have a 'stanfordlabs' Flywheel account.

We continue to add functionality into the **vistalab/pbrt-V3-spectral** docker container.  At this time, we are introducing the ability to move the (x,y,z) position of the lens surfaces and to specify many additional properties of a sensor microlens array.


