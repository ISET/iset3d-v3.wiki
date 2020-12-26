
The **iset3d** repository contains methods to render PBRT files into **isetcam** (or **isetbio**) scenes and optical images.  This is an example of a rendered image using these methods.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene.png" width="500" height="281">
</p>

We are developing this toolbox to enable vision scientists and engineers to work with quantitative graphics methods, specifying three-dimensional scenes with physical units.  We think the ability to simulate relatively complex scenes that accurately reflect natural scene properties (illumination, surface reflectance, multiple bounces) will be informative.

A goal in developing the ISET3d functions is to create code that is easy to use and helps make the ideas clear. Computational efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.  Double thanks if you can speed up a calculation and still keept it clear!

We assume that **iset3d** will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

## Overview

The **ISET3d** functions read (**piRead**) a PBRT scene file, parsing its contents into a Matlab class we call a **recipe**.  The user can adjust the recipe properties (**recipe.set()**) to specify how the scene will be rendered. This includes specifying the resolution, number of rays, the optics, the material properties, and the object positions. The recipe data are then written out to a PBRT scene file (**piWrite**).  Finally, the function **piRender** calls a docker image (**vistalab/pbrt-v3-spectral**) to render the scene PBRT file. The rendering options include generating (a) the radiance or irradiance, (b) the depth map, and (c) pixel-by-pixel labels for the material or object.

## ISETCam/Bio integration

When the recipe specifies pinhole optics, piRender returns a scene spectral radiance.  If the recipe specifies a lens, then the pRender output is a spectral irradiance at the surface of the sensor (film). The radiance and irradiance formats are those used by ISETBio and ISETCam (scene and optical image). 

## Name space

We use the name space pi<X> for functions in this repository. The two letters refer to **P**BRT and **I**SET. (The original name of this repository was pbrt2iset).

### Current information

As of December 2020, we are still using PBRT Version 3 as the default throughout ISET3d.  We no longer support the V2 legacy functions.   

We are now working on integrating the methods we added to PBRT V3 into PBRT V4. We are working to understand how we might take advantage of the new GPU features in the Docker environment and on Macs, which do not have NVidia GPUs.  Let us know if you want to help.

We are reorganizing the representation of graphics objects (assets) in the Matlab code.  This work is well under-way in the _material_ branch. We hope to merge that work into the dev branch in January, 2021.

## Background
This [link describing pbrt](https://www.pbrt.org/fileformat-v3.html#overview) is important for understanding the parameters  that control PBRT rendering.


