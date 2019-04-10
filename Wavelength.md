* [s_chromaticAberrationv3.m](https://github.com/ISET/iset3d/blob/master/scripts/pbrtV3/s_chromaticAberrationv3.m)

The scene and optical image (oi) are always returned with 31 wavelength samples 400:10:700 During rendering, everything is represented as a spectrum.  Typically, lights and surfaces in the scene are represented by RGB values. For spectral rendering, these are promoted (in PBRT) to 31 wavelength values.  The spectral promotion is described in the PBRT book (Chapter 5, around page 325). The scene ray tracing calculation identifies a spectrum with the ray; and when the ray interacts with a surface and is scattered some direction, the ray's spectrum is modified.

Ray tracing through the lens is handled differently. To see why this is necessary, consider that an RGB representation is not adequate because the lens is transparent. To calculate the path of a ray passing through the lens, we must calculate at specific wavelengths and account for the index of refraction of each surface.  We specify the wavelengths used for calculating passage through the lens using

    thisR.set('chromatic aberration',val)

If val is true, then chromatic aberration is enabled and measured using 8 bands between 400 and 700nm.  If val is a numeric, say 4, then chromatic aberration is evaluated for val bands.  To turn off chromatic aberration set val to false.  Turning on chromatic aberration slows down the calculation.

Setting the number of wavebands to 0 or 1 uses only 1 waveband, and thus no chromatic aberration.  Setting to 2 or more wavebands starts to produce chromatic aberration results.

Notice that even though we have a small number of bands for the chromatic aberration calculation, we are still returned 31 wavelength bands in the oi.
