## Wavelength

The scene and oi are always returned with 31 wavelength samples 400:10:700 During rendering, everything is represented as a spectrum.  Typically, lights and surfaces in the scene are represented by RGB values. For spectral rendering, these are promoted (in PBRT) to 31 wavelength values.  The spectral promotion is described in the PBRT book (Chapter 5, around page 325). The scene ray tracing calculation identifies a spectrum with the ray; and when the ray interacts with a surface and is scattered some direction, the ray's spectrum is modified.

Ray tracing through the lens is handled differently. To see why this is necessary, consider that an RGB representation is not adequate because the lens is transparent. To calculate the path of a ray passing through the lens, we must calculate at specific wavelengths and account for the index of refraction of each surface.  We specify the wavelengths used for calculating passage through the lens using

    thisR.set(

When we render we use only one wavelength (550nm).  The scene and oi wavelengths are converted to the 31 samples from the RGB specifications of the surfaces and the lights.

To do the ray tracing at multiple wavelengths, we set the recipe parameters.  This is how we get a proper chromatic aberration run.  Show that even when we set the wavelengths to 8 bands, we get back 31 bands.

Should we have a method that pulls out the true wavebands when we run with chromatic aberration?  Setting the number of wavebands to 0 or 1 uses only 1 waveband, and thus no chromatic aberration.  Setting to 2 or more wavebands starts to produce chromatic aberration results.
