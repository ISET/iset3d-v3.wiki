The pbrt2ISET scripts have a common architecture described in the HOME page.

Three scripts illustrate the process

    s_piReadRender - renders using pinhole optics and generate an ISET scene
    s_piReadRenderLens - adds a lens file and focuses, generating an ISET optical image
    s_piReadRenderLF - add a microlens array generating an optical image for a light field camera.

Read the PBRT scene, which is represented as a pbrt file in a directory that contains all of its dependencies (textures, brdfs, geometry, spds). 

    thisR = piRead(pbrtSceneInput) 

The piRead function analyzes the pbrt scene file and creates a rendering recipe.  We often use the symbol thisR for the object that continas the recipe.

Edit the recipe parameters to your liking.  We use 

     thisR.set(parameter,value) 

to adjust the recipe parameters, including the location where the modified file will be saved for running the docker container.

Save out the information.  This function copies all of the information in the pbrt scene directory to the working directory where the docker image will run.  It also copies the lens file, if needed.  Lens files are stored in data/lens directory.
    
    piWrite(thisR)

Finally, invoke the docker image to render.  If the optics are pinhole, then a scene will be returned.  If the optics are lens or light field, then an optical image will be returned.

    ieObject = piRender(thisR)

