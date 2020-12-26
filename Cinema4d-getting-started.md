[Back to Cinema4D](Cinema4d-overview)

PBRT represents its scenes using text files. This often makes it very difficult to create new scenes to render using PBRT and ISET3d. To overcome this, we create new scenes using Cinema4D (C4D) and export them to a PBRT/ISET3d compatible format using an exporter. In this wiki page, we walk through the steps needed to create a scene in C4D, export it into a compatible PBRT format, and finally read and render the new PBRT scene using ISET3d.

# Setup

Before starting, you will need the following:

### Cinema4D ###

C4D is a popular 3D modeling program. We use it over other 3D modeling programs because a well-written C4D to PBRT exporter was already included in the PBRTv3 distribution. We have made some adjustments to the original exporter to work with ISET3d, so be sure to get our version (see below).

Unfortunately, C4D is not open-source and you will need a license to run it. If you are a student, you can get [a free academic license](https://www.maxon.net/en-us/training/educational-solutions/educational-solutions/students/). Otherwise, you might try getting [a trial version](https://www.maxon.net/en-us/try/demo-download/). The trial version does not allow you to save, but you can still create scenes and export them into PBRT as long as you do it in one sitting.

### C4D to PBRT exporter ###

We have made some modifications to the C4D exporter to write PBRT files in an ISET3d compatible format. You can download our modified exporter [here](https://github.com/ISET/iset3d/tree/master/utilities/exporter). Depending on which version of Cinema4D you are using, the installation instruction differ:

* **R15-R19:** Place the entire `PBRT Export` folder inside the plugins folder for C4D. For example, on my OSX machine, I put it in: `⁨Applications⁩/MAXON⁩/⁨Cinema 4D R19 Student⁩/plugins⁩`. 

* **R20:** Place the `PBRT Export` folder somewhere on your machine. Go to `Edit -> preferences` in the `Plugins` section. Under `Search Paths`, click `Add Folder` and add the `PBRT Export` folder. 

If you already have C4D open, exit and reopen so the plugin is run properly. You should see an `Export to PBRT...` option in the `Plugins` tab on the top of the program. 

# Create a scene

I've created a simple scene shown below. There are three simple objects, a gray plane, a red cube, and a blue torus. The gray plane is placed 2 meters away from the origin, along the z-axis. The red cube is 1 meter away, and the blur torus is 1.5 meters away. You can download a copy of this C4D file near the end of this page. 

![](https://i.imgur.com/bUDKkyK.png)

### Scene Scale (very important!) ###

Having the correct scene scale is _very_ important to getting the scene rendered correctly. In fact, when my exported scene is rendering strangely or not at all, 9/10 times it's a scaling error. ISET3d and PBRT expect that each "unit" in the C4D scene corresponds to 1 meter. This requires you to check two things. 

Check that your C4D project has the right `Project Scale` settings. This is important, since the exporter automatically converts to meters depending on what the scale setting is. This can lead to a lot of confusion; you might build everything under the impression that things are set to meters, but the project is actually set to centimeters. When exporting, the whole scene will then be automatically and incorrectly scaled 100x.

Go to `Edit -> Project Settings` and check the scale as shown in the red circle below:

![](https://i.imgur.com/PA1jEEA.png)

If you mistakenly created the scene under the wrong project scale, you can hit the `Scale Project...` and put in the multiplier that you want to apply to the entire scene. 

The second thing to double-check is the grid spacing in the viewport. Make sure it is a reasonable number that corresponds to how you want your scene scaled. See the red circle below:

![](https://i.imgur.com/AeQ6T94.png)

To change display unit to meters, go to `Edit -> Preferences -> set Unit Display to meters`. See below:

![](https://i.imgur.com/mUgCZYi.png?1)
 
### Camera Location (also important!) ###

By default, the exporter will match the exported PBRT camera location to your current viewport. In other words, the PBRT scene will generally look the way your viewport looks in C4D. You have two options, you can move the viewport to the angle you want your scene to be rendered. Or if you'd like to be more exact, you can create a camera object in C4D and lock your viewport to the C4D camera.

For this scene, I want the camera to be at the origin and looking down the z-axis. I've put in a camera object in C4D that matches what I want:

![](https://i.imgur.com/CGXx7eC.png)

(Your camera representation in the viewport might look a bit strange due to the scene scaling and the default C4D settings for its focal length and size, but right now we only care for its orientation and position.)

To lock your viewport to the camera, you can hit `Cameras -> Use Camera --> [Your Camera Name]`. See below:

![](https://i.imgur.com/C0rG7zo.png)

Now the viewport matches the camera view.

![](https://i.imgur.com/PBFnQkp.png)

# Export to PBRT

Click `Export to PBRT...` in the `Plugins` tab. 

![](https://i.imgur.com/EfYZ8Xa.png)

Make sure the `Mode` is set to `Export`. You can leave everything else as default. The Renderer path can be left empty, since we are not yet rendering using PBRT (that will be done within ISET3d). 

![](https://i.imgur.com/qQkbLjD.png)

Hit the start button and write the PBRT file out to a chosen folder. You should get three files out: `XXX.pbrt`, `XXX_geometry.pbrt`, and `XXX_materials.pbrt` ("XXX" being your chosen output name - I used "testScene"). The first is the main PBRT rendering script, the latter two hold the geometry and material information and are linked to `XXX.pbrt`. Be sure all three files always stay together in the same folder.

Feel free to open these files in any text editor to take a look at them. If you are familiar with the PBRT syntax, you will notice that the camera location is stored in the `Transform` line in `XXX.pbrt`. You will also notice that the materials you defined in C4D are all written out to `XXX_materials.pbrt`. Each material name is referenced in `XXX_geometry.pbrt`, and both files are included in the `XXX.pbrt` file. If you want a quick method to understand a particular parameter in PBRTv3, take a look at the file format overview [here](https://www.pbrt.org/fileformat-v3.html#overview). 

### A note on C4D parameters ###

Not all C4D parameters are "export-able" to PBRT. Only basic parameters are directly translated to PBRT, the rest are often filled with generic values. Because of this, your scene may not render the same in PBRT as it does in C4D. However, the geometry and basic material properties should be translated to PBRT, which are the most important pieces of the scene. Often times, we tweak scenes manually after exporting to get the best-looking scenes possible. 

However, one should be careful about modifying the text files directly and outside of ISET3d. We rely on the syntax formatting of these PBRT files when parsing in ISET3d, so if they are modified "incorrectly" there is a chance the ISET3d parser may not be able to interpret them anymore. 

# Reading and Rendering in ISET3d

You can find the C4D file and the exported PBRT files from this example [here](https://drive.google.com/open?id=1FJ70JfT4_iLlrm05Hjnw7sR-NUygT2VD). The next step is to import the newly created PBRT files into ISET3d, where they will be converted into an ISET3d "renderRecipe." The renderRecipe class allow us to programmatically read and modify all aspects of rendering associated with a PBRT file, from the camera to the assets, all within MATLAB. 

I've written a tutorial scene that demonstrates reading in the above PBRT files, doing some final modifications, and rendering using ISET3d. [You can find the tutorial in the repository here](https://github.com/ISET/iset3d/blob/master/tutorials/cinema4d/t_renderC4DScene.m).

We recommend reading through the above tutorial to see how to render your new PBRT file using ISET3d. The tutorial goes over the following steps:
1. Read the newly exported `XXX.pbrt` files into ISET3d.
2. Modify the exporter's default lighting.
3. Adjust the rendering parameters.
4. Change the camera to a perspective/thin lens camera and adjust its focus and aperture.
5. Render twice, once with the camera focused at the red cube. The second with the focus adjusted to the blue torus.

You should end up with the following two renders after running the tutorial:
![](https://i.imgur.com/qEimOww.png)
![](https://i.imgur.com/vA6LTR4.png)



















