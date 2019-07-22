PBRT represents its scenes using text files. This often makes it very difficult to create new scenes to render using PBRT and ISET3d. To overcome this, we create new scenes using Cinema4D and export them to a PBRT/ISET3d compatible format using an exporter. Below we walk through the steps needed to create and export a scene in C4D. 

# Setup

Before starting, you will need the following:

### Cinema4D ###

C4D is a popular 3D modeling program. We use it over other 3D modeling programs because a well-written C4D to PBRT exporter was already included in the PBRTv3 distribution. We have made some adjustments to the original exporter to work with ISET3d, so be sure to get our version (see below).

Unfortunately, C4D is not open-source and you will need a license to run it. If you are a student, you can get [a free academic license](https://www.maxon.net/en-us/training/educational-solutions/educational-solutions/students/). Otherwise, you might try getting [a trial version](https://www.maxon.net/en-us/try/demo-download/). The trial version does not allow you to save, but you can still create scenes and export them into PBRT as long as you do it in one sitting.

### C4D to PBRT exporter ###

We have made some modifications to the C4D exporter to write PBRT files in an ISET3d compatible format. You can download our modified exporter [here](https://drive.google.com/open?id=1s1ksdh2dEKqJkVLMKoPGeQDuboDDlpKn). Unzip the folder and place it in the plugins folder for C4D. On my OSX machine, I would put it in: `⁨Applications⁩/MAXON⁩/⁨Cinema 4D R19 Student⁩/plugins⁩`. If you already have C4D open, exit and reopen so the plugin is run properly.

# Create a scene

I've created a simple scene shown below. There are three simple objects, a gray plane, a red cube, and a blue torus. The gray plane is placed 2 meters away from the origin, along the z-axis. The red cube is 1 meter away, and the blur torus is 1.5 meters away. 

![](https://i.imgur.com/bUDKkyK.png)


