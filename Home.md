
We use the **pbrt2ISET** repository to render PBRT files into ISET (or ISETBIO) scenes and optical images. 

The functions in **pbrt2ISET** read a PBRT scene file, parse its contents into a 'recipe' object that defines the critical elements of the PBRT scene file (**piRead**).  The user adjusts the recipe properties to set how the scene will be rendered. The adjusted scene pbrt file is saved to a directory (**piWrite**) that the docker image (vistalab/pbrt-v2-spectral)  mounts to render (**piRender**).

The goal of the toolbox is to help people start with a PBRT scene file (V2 now, V3 later) and convert the PBRT scene using our PBRT docker image into either an ISET scene (pinhole optics) or an ISET optical image (including lens model).

We assume this code will be used as a toolbox (library) on the user's path; the user's project will be in a separate repository. 

During the initial development, we will experiment with methods and functions. We hope this toolbox will stabilize by the summer of 2018.  We are already using it, with the understanding that it continues to change substantially.

The two main criteria are to (a) provide functionality and (b) write the code clearly so that the scientific or engineering ideas are transparent to users (especially Stanford students!).  Efficiency is valuable, but a secondary concern.  Please let us know if you have a clearer way to implement an idea, or you propose a clarifying comment in the code or wiki.

The paragraphs below are a conceptual overview.  More detailed examples are in the [Local data examples](Local-data-examples) page.





