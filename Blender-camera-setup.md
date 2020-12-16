[Back to Create Blender scene](Create-Blender-scene)

## Set up the camera
By default, a camera is included in a new Blender scene (circled in yellow below). You can see in the picture below that the default camera position is off to the side, so that the camera is viewing the cube in the scene (located at the origin) at an angle. For use in iset3d, you may find it useful to align the camera to look head on at the origin. Then, when you want to move an object in your scene directly to the right, for example, you can move it directly along the x-axis.  

![](https://i.imgur.com/WkOVbxg.png)

To align the camera to look head on at the origin:
* Select the camera by left-clicking the camera in the scene (circled in yellow above).
* Click [n] to open the `Transform` menu (Circled in red above).
* Edit the `Location` to:
  * `X`: 0 m
  * `Y`: -10 m (this sets the distance of the camera to 10 m, but you may want to edit this later to zoom in or zoom out)
  * `Z`: 0 m
* Edit the `Rotation` to:
  * `X`: 90 deg
  * `Y`: 0 deg
  * `Z`: 0 deg

Your camera should now look like this:

![](https://i.imgur.com/2woROAb.png)

## Switch to camera view
You may find it useful to toggle between the camera view (what the camera sees, and thus, how your scene will look in iset3d) and other views. To switch to camera view (or back to your original view if you're in camera view):
* Click `View -> Cameras -> Active Camera` (as in the picture below)

![](https://i.imgur.com/CvCG5zQ.png)
