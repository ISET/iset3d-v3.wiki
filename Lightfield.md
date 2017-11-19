


### Light field example
To create a light field camera, we adjust the recipe this way.
```
%% Modify the recipe for a light field camera
thisR.set('camera','light field');
thisR.set('n microlens',[128 128]);
thisR.set('n subpixels',[7, 7]);
thisR.set('microlens',1);   % Not sure about on or off
thisR.set('aperture',50);
thisR.set('rays per pixel',128);
thisR.set('light field film resolution',true);

% We need to move the camera far enough away so we get a decent focus.
thisR.set('object distance',35);   % I guess about 10 mm away because the scene is tiny
thisR.set('autofocus',true);
```
Then run write the file, run the docker container, and show as above.

### Camera position and direction
To adjust the position of the camera or the direction that it is looking towards, we vary the lookAt variable.  This type of code can be used to create a stereo pair.
  
```
%%  Make an image with a camera positioned adjacent to the original
% This is the original
lookAt = thisR.get('lookAt');

% We reset the camera position using the 'from' variable
thisR.set('from',lookAt.from + [1 0 0]);
```
