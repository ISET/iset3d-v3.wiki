* **s_piReadRenderLens** - renders with a lens and autofocus, generating an ISET optical image
* [Lens file format](lens-description) 
* To work with lenses beyond the minimal features implemented in **isetcam**, download the [**isetlens toolbox**](https://github.com/isetcam/isetlens/wiki)
* TODO - setting focus and depth of field

***
[**t_piIntro_lens**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_lens.m).  Illustrates how to create a realistic camera to render an optical image.  This script uses the RDT to download the ChessSet.  It then loads in the lens (dgauss.22deg.50.0mm.dat) and renders three times with three different aperture sizes.  Notice that the small pawn on the right remains in focus.  As the lens aperture increases, the depth of field narrows.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/depthOfField.png" width="780" height="150">
</p>

#### The lens specification
The lenses are stored in [data/lens](https://github.com/RenderToolbox/pbrt2ISET/tree/master/data/lens).  That directory includes both lens files and information about how their focal length varies with object distance.

```
%% Modify the recipe, thisR, to adjust the rendering
thisR.set('camera','realistic');
thisR.set('aperture',2);  % The number of rays should go up with the aperture 
thisR.set('film resolution',256);
thisR.set('rays per pixel',128);
```
#### Set the focus
We use autofocus to set up the camera distance
```
% We need to move the camera far enough away so we get a decent view.
objDist = thisR.get('object distance');
thisR.set('object distance',3.5*objDist);
thisR.set('autofocus',true);
```

But for this particular case, we wanted to hold the focus on the pawn in the image, so we set

    thisR.set('focus distance',0.45);


## Wavelength

The scene and oi are always returned as 31 wavelength samples 400:10:700

However, when we do the rendering we use only one wavelength (550nm).  The scene and oi wavelengths are converted to the 31 samples from the RGB specifications of the surfaces and the lights.

To do the ray tracing at multiple wavelengths, we set the recipe parameters.  This is how we get a proper chromatic aberration run.  Show that even when we set the wavelengths to 8 bands, we get back 31 bands.

Should we have a method that pulls out the true wavebands when we run with chromatic aberration?  Setting the number of wavebands to 0 or 1 uses only 1 waveband, and thus no chromatic aberration.  Setting to 2 or more wavebands starts to produce chromatic aberration results.
