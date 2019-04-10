**s_piReadRenderLookAt** - change the camera position and lookat direction

Also, moving the camera and showing camera blur/shake ... in t_piIntroduction05 for the moment.  We might separate that out into a separate file.

### Camera position and direction
To adjust the position of the camera or the direction that it is looking towards, we vary the lookAt variable.  This type of code can be used to create a stereo pair.
  
```
%%  Make an image with a camera positioned adjacent to the original
% This is the original
lookAt = thisR.get('lookAt');

% We reset the camera position using the 'from' variable
thisR.set('from',lookAt.from + [1 0 0]);
```

![Teapot view 1](https://github.com/RenderToolbox/pbrt2ISET/wiki/images/teapotView3.png)
![Teapot view 2](https://github.com/RenderToolbox/pbrt2ISET/wiki/images/teapotView2.png)

## Camera motion
[**t_piIntro_cameramotion**](https://github.com/ISET/iset3d/blob/master/tutorials/introduction/t_piIntro_cameramotion.m). The camera can be assigned a translation or rotation during the simulated 'exposure' opening. This script shows how to set up the camera translation and rotation parameters.

The three ISETCam camera motion scenes, without the labels, that will appear in the sceneWindow are:
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/motioncamera.png" width="992" height="247">
</p>
