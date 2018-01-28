* s_metadataExamples.m  - illustrate how to calculate pixel-level metadata

***

## Pixel-label labels (metadata)

There are applications, say machine-learning, in which we want to know label the image content.  The PBRT scenes are created from graphics data, which permits us to return pixel-wise labels of the properties at each pixel.  This is implemented in the *piRender* function has a parameter 'renderType'.  Using this parameter you can return an image with a specific type of label (metadata) at each pixel, rather than the radiance or irradiance data. 

At present, the four 'renderType' values are

    {'depth','mesh','material','coordinates'}

Examples of the calls for the different metadata types are
```
depthImage = piRender(thisR,'renderType','depth'); % This just returns a 2D image
meshImage  = piRender(thisR,'renderType','mesh'); % This just returns a 2D image
matImage   = piRender(thisR,'renderType','material'); % This just returns a 2D image
```
The renderType of 'coordinates' is only implemented for PBRT-V3 at present
```
coordImage = piRender(thisR,'renderType','coordinates'); % This just returns a 2D image
```

## Example
The *s_metadataExamples.m* script shows how to compute the different types of metadata, and you can try it with several scenes.  The basic rendering is as usual

```
ieInit;
if ~piDockerExists, piDockerConfig; end
fname = fullfile(piRootPath,'data','NumbersAtDepth','numbersAtDepth.pbrt');
thisR.set('camera','pinhole');

% Write out the recipe
[p,n,e] = fileparts(fname); 
thisR.set('outputFile',fullfile(piRootPath,'local',[n,e]));
piWrite(thisR);

% A 2D image whose integer values are the material index at each pixel
matImage = piRender(thisR,'renderType','material'); 

vcNewGraphWin;
imagesc(matImage); axis image;
title('Material'); colorbar;
```

The scene radiance, materials, and mesh identity images are below.
<p align="center">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/metadataScene.png" width="250" height="250">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/metadataMaterial.png" width="250" height="250">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/metadataMesh.png" width="250" height="250">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/metadataDepth.png" width="250" height="250">
</p>

