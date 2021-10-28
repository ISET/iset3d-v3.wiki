The **ISET3d** repository is an imaging toolbox that contains code allowing Matlab users to render PBRT files into **isetcam** (or **isetbio**) scenes and optical images.  As an example here is a synthetic image rendered using ISET3d:

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene.png" width="500" height="281">
</p>

We are developing this toolbox to enable vision scientists and engineers to work with quantitative graphics methods, specifying three-dimensional scenes with physical units.  Further, because these scenes are synthetic they can be labeled precisely and accurately, and thus be used for Machine Learning applications. 

ISET3d provides the ability to create physically-realistic complex scenes -- with labels -- that accurately represent natural scene properties (illumination, surface reflectance, multiple bounces) which we hope will advance science and engineering. 

ISET3d is fully integrated with [ISETCam](https://github.com/isetcam/isetcam/wiki) and [ISETBio](https://github.com/isetbio/isetbio/wiki). 
A goal of the whole ISET software collection, just as with PBRT, is for the code to make the ideas clear. Computational efficiency is valuable, but a secondary concern.  

[NOTE: Please let us know if you have a clearer way to implement an idea, or please propose a clarifying comment in the code or wiki.  Double thanks if you can speed up a calculation and still keep it clear!]

We assume that **ISET3d** will be used as a toolbox (library) and placed on the user's Matlab path. Users should keep their projects in a separate directory, and if you use git, into a separate repository. 

## Workflow

The **ISET3d** functions read (**piRead**) a PBRT scene file, parsing the PBRT scene file contents into a Matlab class we call a **recipe**.  The user can adjust the recipe properties (**recipe.set()**) to specify how the scene will be rendered. This includes specifying the spatial resolution, number of rays, the multi-element optics, the material properties, and the object positions. The recipe data are then written out to a PBRT scene file (**piWrite**).  Finally, **piRender** calls a docker image (**vistalab/pbrt-v3-spectral**) to render the the recipe. The rendering options include generating (a) the radiance or irradiance, (b) the depth map, and (c) pixel-by-pixel labels for the material or object.

## ISETCam/Bio integration

When the recipe specifies pinhole optics, piRender returns a scene spectral radiance.  If the recipe specifies a lens, then the pRender output is a spectral irradiance at the surface of the sensor (film). The radiance and irradiance formats are those used by ISETBio and ISETCam (scene and optical image). 

## Relevant tutorials

* [**t_piIntro.mlx**](https://htmlpreview.github.io/?https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro.html) - Illustrates the basics of ISET3d.

## Naming Convention

We use the prefix pi<X> for functions in this repository. The two letters refer to **P**BRT and **I**SET. (The original name of this repository was pbrt2iset). This prefix acts as an informal version of a namespace.

### Ongoing activities

* December 2020 - We are using PBRT Version 3 as the default throughout ISET3d.  We no longer support the V2 legacy functions.   
* April 2021 - We reorganized the representation of graphics assets (objects and transformations) into a tree.
* October 2021 - Led by Zhenyi Liu, we are moving from PBRT V3 to PBRT V4. We have a working version of that implementation;  our current research still uses V3. 


