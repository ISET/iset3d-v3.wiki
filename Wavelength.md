* [s_chromaticAberrationv3.m](https://github.com/ISET/iset3d/blob/master/scripts/pbrtV3/s_chromaticAberrationv3.m)

The scene and optical image (oi) are always returned with 31 wavelength samples 400:10:700 During rendering, everything is represented as a spectrum.  Typically, lights and surfaces in the scene are represented by RGB values. For spectral rendering, these are promoted (in PBRT) to 31 wavelength values.  The spectral promotion is described in the PBRT book (Chapter 5, around page 325). The scene ray tracing calculation identifies a spectrum with the ray; and when the ray interacts with a surface and is scattered some direction, the ray's spectrum is modified.

Ray tracing through the lens is handled differently. To see why this is necessary, consider that an RGB representation is not adequate because the lens is transparent. To calculate the path of a ray passing through the lens, we must calculate at specific wavelengths and account for the index of refraction of each surface.  We specify the wavelengths used for calculating passage through the lens using

    thisR.set('chromatic aberration',val)

If val is true, then chromatic aberration is enabled and measured using 8 bands between 400 and 700nm.  If val is a numeric, say 4, then chromatic aberration is evaluated for val bands.  To turn off chromatic aberration set val to false.  Turning on chromatic aberration slows down the calculation.

Setting the number of wavebands to 0 or 1 uses only 1 waveband, and thus no chromatic aberration.  Setting to 2 or more wavebands starts to produce chromatic aberration results.

Notice that even though we have a small number of bands for the chromatic aberration calculation, we are still returned 31 wavelength bands in the oi.

### Additional Discussion ### 

_The following was written as a response to a reviewer's question. It's an alternative explanation as to why we use these "chromatic aberration" bands, and how many are necessary._

The PBRT container represents surfaces and lights at 31 wavelengths between 400 and 700 nm, and this is the wavelength sampling of the calculated retinal irradiance.  Because of the high computational cost, we often trace a subset of wavelengths through the lens. Tracing each wavelength sample separately makes the rendering approximately 31 times slower.

It is important to sample enough wavelengths to model chromatic aberration accurately. The index of refraction is a slowly varying function of wavelength, and thus a 450 nm ray follows a very similar path through the lens as, say, a 460 nm ray. Hence, we assume that a certain “band” of wavelengths will follow the same path through the lens. 

By rendering a slanted edge through the eye while varying the number of bands, we have found that between 8 to 16 bands are enough to accurately capture chromatic aberration effects at the resolution of the cone mosaic. You can see the results in the figure below. Visually, we can see that the breakup of colors seems to settle between 8 and 16 bands. This seems to be a good rule of thumb for reducing rendering time but still maintaining accurate chromatic aberration effects. 

Once the rays begin interacting with the surfaces and lights, all calculations are interpolated to the 31 wavelength sampling density.
