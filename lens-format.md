* Lens file format
* Accompanying files

***

Lens files are stored in a simple text format that is used by PBRT V2.   The convention is to have the text file extension by '.dat'. A number of lens files are stored in piRootPath/data/lens.  (We may need to adjust the format as we start using PBRT V3, right TL?). An example of a very simple lens file is
```
# 2 Element simple lens		
#    focal length (in mm)     
50					
#    radius	 axpos	   N	aperture
     67	          1.5	  1.65	  25
     0	          1.5	  1.65	  25
    -67	           0	  1	  25
```

"#" is a comment and won't be read in my the parser. 
 
The first number (50 in this example) is the effective focal length of the lens.
The next comment line typically defines the four lens parameters.

There is one row for every spherical surface in the multi-element lens.  The first row corresponds to the surface closest to the scene and the last row to the surface closest to the sensor (film).  For each surface we have 4 values. 

1. The radius of curvature (the reciprocal of the curvature), the axis position, the index of refraction (N) and the lens aperture. A positive radius means the element is curved toward the sensor while a negative one means its curved toward the scene. Note that his is a convention chosen by us, and the convention used in other lens files might be different, so definitely double check. Units are millimeters. 

2. The second value, labeled "axpos" is also known as the "thickness" in Zemax in millimeters. It's the distance between the current surface and the next one to its right (toward the sensor). This distance is measured along the optical axis. The total lens thickness would therefore be the sum of this column. Note that the final thickness for the 11th surface is 0, because there's nothing to the right of it. The distance between the last lens element and the sensor is specified as the "filmDistance" parameter in pbrt-v2-spectral. 

3. The third value, labeled "N" is the index of refraction of the material to the right of the current surface. Note that the 11th surface has a index of refraction of 1, since we assume the medium between the lens and the sensor is air. By default we assume the medium to the left of the first element is also air. 
 
4. The fourth and final value, labeled "aperture" is also known as the "clear semi-diameter" in Zemax. It's essentially the vertical size of the surface; how tall or short it is in millimeters. 

Here is a picture of a more complex lens, a double-gaussian lens that contains 11 surfaces. In this example, the 6th surface is actually the aperture.

<p align="center">
<img src="https://github.com/RenderToolbox/pbrt2ISET/wiki/images/lensFormat.png" width="378" height="317">
</p>


 

 

One last thing to note is the lens aperture is also treated as a surface. It's the 6th element in this lens. It's identified by it's radius of 0 and it has an index of refraction of 0 (we assume the material to the right of the aperture is the same as the one to the left of it.)
 
Right now we assume that the surface are a spherical elements. Aspherical elements are theoretically possible but would require some significant changes to PBRT, including changing the lens file format to include x/y curvatures and x/y conic constants. It would also require changing the calculations for how we trace rays through lens system. This might require a new type of camera class altogether. 