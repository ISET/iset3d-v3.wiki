* s_metadataExamples.m  - illustrate how to calculate pixel-level metadata

***

## Pixel-label labels (metadata)

In many applications, say machine-learning, we want to know the metadata that gave rise to the radiance at each pixel.  The *piRender* function has a parameter 'renderType', that allows you to return a file with a specific type of metadata, rather than the radiance or irradiance data. The optional renderType parameters are

    {'depth','mesh','material','coordinates'}

Examples of the calls for the different metadata types are
```
depthImage = piRender(thisR,'renderType','depth'); % This just returns a 2D image
meshImage  = piRender(thisR,'renderType','mesh'); % This just returns a 2D image
matImage   = piRender(thisR,'renderType','material'); % This just returns a 2D image
```
The renderType of 'coordinates' is only available for PBRT-V3 at present
```
coordImage = piRender(thisR,'renderType','coordinates'); % This just returns a 2D image
```

## Example
The *s_metadataExamples.m* script shows how to compute the different types of metadata, and you can try it with several scenes.  The images here show the numbersAtDepth.pbrt scene example.  The scene radiance, materials, and mesh identity images are below.
<p align="center">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/metadataScene.png" width="250" height="250">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/metadataMaterial.png" width="250" height="250">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/metadataMesh.png" width="250" height="250">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/metadataDepth.png" width="250" height="250">
</p>

