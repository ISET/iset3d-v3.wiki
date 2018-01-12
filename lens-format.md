Lens files are stored in a simple text format that is used by PBRT V2.  We may need to adjust this as we work towards PBRT V3 (TL?)  The convention is to have the text file extension by '.dat'.

"#" is a comment and won't be read in my the parser. 
 
At the top, we have the first number (50 in this example) which should correspond to the effective focal length of the lens.
 
Next, we have one row for every spherical surface in the lens. The first row corresponds to the surface closest to the scene and the last row to the surface closest to the sensor; in other words as we move from top to bottom we move from the scene to the sensor.
 
Here is a picture of a similar, double-gaussian lens to the one you attached. I've labeled the 11 surfaces:

<p align="center">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/lensFormat.png" width="378" height="317">
</p>

Note that the 6th surface is actually the aperture.
 
For each surface we have 4 values, one in each column. 
 
The first value is the radius, which is the reciprocal of the curvature. A positive radius means the element is curved toward the sensor while a negative one means its curved toward the scene. Note that his is a convention chosen by us, and the convention used in other lens files might be different, so definitely double check. Units are millimeters. 
 
The second value, labeled "axpos" is also known as the "thickness" in Zemax in millimeters. It's the distance between the current surface and the next one to its right (toward the sensor). This distance is measured along the optical axis. The total lens thickness would therefore be the sum of this column. Note that the final thickness for the 11th surface is 0, because there's nothing to the right of it. The distance between the last lens element and the sensor is specified as the "filmDistance" parameter in pbrt-v2-spectral. 
 
The third value, labeled "N" is the index of refraction of the material to the right of the current surface. Note that the 11th surface has a index of refraction of 1, since we assume the medium between the lens and the sensor is air. By default we assume the medium to the left of the first element is also air. 
 
The fourth and final value, labeled "aperture" is also known as the "clear semi-diameter" in Zemax. It's essentially the vertical size of the surface; how tall or short it is in millimeters. 
 
One last thing to note is the lens aperture is also treated as a surface. It's the 6th element in this lens. It's identified by it's radius of 0 and it has an index of refraction of 0 (we assume the material to the right of the aperture is the same as the one to the left of it.)
 
Right now we assume that the surface are a spherical elements. Aspherical elements are theoretically possible but would require some significant changes to PBRT, including changing the lens file format to include x/y curvatures and x/y conic constants. It would also require changing the calculations for how we trace rays through lens system. This might require a new type of camera class altogether. 