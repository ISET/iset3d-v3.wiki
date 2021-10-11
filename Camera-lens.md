* **s_piReadRenderLens** - renders with a lens and autofocus, generating an ISET optical image
* [Lens file format](lens-description) 
* To work with lenses beyond the minimal features implemented in **isetcam**, download the [**isetlens toolbox**](https://github.com/isetcam/isetlens/wiki)
* TODO - setting focus and depth of field

We link from there to [ISETlens](https://github.com/ISET/isetlens/wiki) also, where there are more Matlab based lens tools and some descriptions of the diffraction-limited algorithm we use in ISET3d.

***
[**t_piIntro_lens**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_lens.m).  Illustrates how to create a realistic camera to render an optical image.  This script uses the RDT to download the ChessSet.  It then loads in the lens (dgauss.22deg.50.0mm.dat) and renders three times with three different aperture sizes.  Notice that the small pawn on the right remains in focus.  As the lens aperture increases, the depth of field narrows.

<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/depthOfField.png" width="780" height="150">
</p>
<p align="center">
For more detail, paste the image into PowerPoint or Keynote.
</p>

#### The lens specification
The lenses are stored in [data/lens](https://github.com/RenderToolbox/pbrt2ISET/tree/master/data/lens).  That directory includes both lens files and information about how their focal length varies with object distance.

#### Set the focus
For this particular case, we wanted to hold the focus on the pawn in the image

    thisR.set('focus distance',0.45);

We can also use autofocus to set up the camera distance
```
% We need to move the camera far enough away so we get a decent view.
objDist = thisR.get('object distance');
thisR.set('object distance',3.5*objDist);
thisR.set('autofocus',true);
```

[Lens Chromatic aberration](Lens-Chromatic-Aberration)



### Notes

In 2019 we added significant functionality to the lens modeling. We added functionality for detailed modeling of certain aspherical lenses and microlenses (thanks Michael Mara!).  You can read much more about this in the [Lightfield](https://github.com/ISET/iset3d/wiki/Camera-lightfield) section of this wiki.

