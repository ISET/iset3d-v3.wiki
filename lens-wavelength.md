Many things to describe and illustrate here, based on conversations with TL.

The scene and oi are always returned as 31 wavelength samples 400:10:700

However, when we do the rendering by default we use only one wavelength (550nm).  The wavelength is converted to the 31 samples from the RGB specifications of the surfaces and the lights.

To do the ray tracing at multiple wavelengths, we set the recipe parameters.  This is how we get a proper chromatic aberration run.  Show that even when we set the wavelengths to 8 bands, we get back 31 bands.

Should we have a method that pulls out the true wavebands when we run with chromatic aberration?  Setting the number of wavebands to 0 or 1 uses only 1 waveband, and thus no chromatic aberration.  Setting to 2 or more wavebands starts to produce chromatic aberration results.
