
The **iset3d** repository contains methods to render PBRT files into **isetcam** (or **isetbio**) scenes and optical images.  This is an example of a rendered image using these methods.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene.png" width="500" height="281">
</p>

We assume that **iset3d** will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

## Overview

The **iset3d** functions read (**piRead**) a PBRT scene file, parsing its contents into a Matlab class we call a **recipe**.  The user can adjust the default recipe properties (**recipe.set()**) to modify how the scene will be rendered. The recipe data define the properties required to write out a complete PBRT scene file (**piWrite**).  The ISET3d function **piRender** calls a docker image (**vistalab/pbrt-v3-spectral**) to render the scene PBRT file.

## ISETCam/Bio integration

When the recipe specifies pinhole optics, piRender returns a scene spectral radiance.  If the recipe specifies a lens, then the pRender output is a spectral irradiance at the surface of the sensor (film). The radiance and irradiance formats are those used by ISETBio and ISETCam (scene and optical image). 

We use the name space pi<X> for functions in this repository. The two letters refer to **P**BRT and **I**SET. (The original name of this repository was pbrt2iset).

A main criteria we apply in developing this toolbox is writing the code so that the scientific or engineering ideas are transparent to users.  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.  Double thanks if you can speed up a calculation and still keept it clear!

### Current information

We use PBRT Version 3 as the default throughout ISET3d.  We no longer support the V2 legacy functions.  We are now working on integrating the methods we added to PBRT V3 into PBRT V4, and understanding how we might take advantage of the new GPU features.

This [link describing pbrt](https://www.pbrt.org/fileformat-v3.html#overview) is important for understanding the parameters  that control PBRT rendering.

We are in the process of completely reorganizing the representation of graphics objects (assets) in the Matlab code.  This work is well under-way in the material branch, and we hope to merge that work into the dev branch in early January.

