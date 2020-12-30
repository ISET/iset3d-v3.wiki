Overview of the camera.


### Example: Stereo

You can move the camera around.  This illustrates how to generate a stereo pair.

```
thisR = piRecipeDefault('scene name','SimpleScene');

% Modify it here
thisR.set('film resolution',[200 150]);
thisR.set('rays per pixel',64);
thisR.set('fov',45);
thisR.set('nbounces',5);

% Instead of perspective (pinhole) let's put in a camera lens
lensname = 'dgauss.22deg.12.5mm.json';
c = piCameraCreate('omni','lens file',lensname);
thisR.set('camera',c);
thisR.set('fov',35);

%% Look at the blue stick figure
blueStick = thisR.get('asset','figure_3m_O','world position');
to   = thisR.set('to',blueStick);

piWrite(thisR); oi = piRender(thisR);
oiWindow(oi);
oiSet(oi,'render flag','hdr');

% Move the camera to the left
from = thisR.get('from');
thisR.set('from',from + [0.1 0 0]);
piWrite(thisR); oi = piRender(thisR);
oiWindow(oi);
```