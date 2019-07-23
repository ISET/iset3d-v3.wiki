* [s_chromaticAberrationv3.m](https://github.com/ISET/iset3d/blob/master/scripts/pbrtV3/s_chromaticAberrationv3.m)

The scene and optical image (oi) are always returned with 31 wavelength samples 400:10:700 During rendering, everything is represented as a spectrum.  Typically, lights and surfaces in the scene are represented by RGB values. For spectral rendering, these are promoted (in PBRT) to 31 wavelength values.  The spectral promotion is described in the PBRT book (Chapter 5, around page 325). The scene ray tracing calculation identifies a spectrum with the ray; and when the ray interacts with a surface and is scattered some direction, the ray's spectrum is modified.

Ray tracing through the lens is handled differently. To see why this is necessary, consider that an RGB representation is not adequate because the lens is transparent. To calculate the path of a ray passing through the lens, we must calculate at specific wavelengths and account for the index of refraction of each surface.  We specify the wavelengths used for calculating passage through the lens using

    thisR.set('chromatic aberration',val)

If val is true, then chromatic aberration is enabled and measured using 8 bands between 400 and 700nm.  If val is a numeric, say 4, then chromatic aberration is evaluated for val bands.  To turn off chromatic aberration set val to false.  Turning on chromatic aberration slows down the calculation.

Setting the number of wavebands to 0 or 1 uses only 1 waveband, and thus no chromatic aberration.  Setting to 2 or more wavebands starts to produce chromatic aberration results.

Notice that even though we have a small number of bands for the chromatic aberration calculation, we are still returned 31 wavelength bands in the oi.

### Additional Discussion ### 

_The following was written as a response to a reviewer's question. It's an alternative explanation as to why we use these "chromatic aberration" bands, and how many are necessary. _

For most aspects of rendering using PBRT, we use a sampling density of 32 wavelengths between 400 and 700 nm. This includes how we represent material reflectance, light spectra, and the rendered retinal irradiance. However, when tracing through the lens, we do not always trace with 32 different wavelength samples. This is because of the high computational cost; instead of tracing a single ray through the lens system, we would have to spawn 32 new rays, each associated with a different wavelength. This would make the rendering approximately 32 times slower.

Tracing wavelength by wavelength through the optics is necessary for modeling chromatic aberration effects in the lens system. At the same time, we do not expect a 450 nm ray to follow a radically different path through the lens than a 460 nm ray. Given the computational overhead of tracing multiple rays of different wavelengths through the lens, we typically assume that a certain “band” of wavelengths will follow the same path through the lens. For example, we might assume that all wavelengths from 400 to 500 nm would follow the same path as a 450 nm ray. 

The subsequent question is then: how many bands are required to accurately capture chromatic aberration effects? To test this, we rendered a slanted edge through the eye using a different number of bands. 0 bands corresponds to using single ray, 4 bands corresponds to one ray per 75 nm, 8 bands corresponds to one ray per 38 nm, etc.
Visually, we saw that the breakup of colors seems to settle between 8 and 16 bands. This seems to be a good rule of thumb for reducing rendering time but still maintaining accurate chromatic aberration effects. 
