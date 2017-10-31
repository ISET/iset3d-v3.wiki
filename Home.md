
The utilities in the pbrt2ISET repository are designed to render ISET data (scenes and oi) from PBRT files.  This is a simpler task than the tasks managed by RenderToolbox4.  We thought it was worthwhile to separate out this task.

The premise is that we have a PBRT scene file that has some initial general blocks, a WorldBegin/WorldEnd block.  The piRead() function comprises a set of utilities that read the blocks in that file and make it possible to adjust parameters from within a Matlab script.  Among the features are incorporating a lens file, setting up the light field camera with multiple microlenses or pinholes, or setting up a pinhole camera.

### Conceptual overview

Then piWrite() function creates the small collection of files that reflect the edits (and brings in the lens file).  Some work remains to complete this in sufficient generality.  In particular, there can be problems with integrating all of the directories (the 'Include' files needed for textures, brdfs, geometry).

The function piDockerConfig and piRender() configures and invokes the pbrt-v2-spectral docker command. The docker run command in piRender is invoked (system(cmd)). Thus, you must have docker installed on your computer.

The rendered data are gathered up and placed in an ISET structure that can be used for simulating different sensor models.

Some small examples will be in included here, and more extensive examples in rtbScenes.

### Relationship to RenderToolbox4

The difference between these functions and the RenderToolbox4 functions concern the starting point.  The RTB methods start with OBJ and MTL files, import them using the mexximp tools, modify them using the utilities there, sweep out across parameters to create Conditions files and Mapping files, and finally write out the mexximp representation into a sequence of PBRT specific renderings.  That is a much more complicated and elaborate task.

The routines here are simpler because we begin with PBRT-V2 files, and we don't concern ourselves with the Conditions and Mappings just yet.  We will loop in the future, but not now.

### PBRT V3

We plan to move to PBRT V3, but this will take a couple of months.

### Cloud computing

Along with this repository, we are going to start one that helps us do this processing in Alibaba-Cloud and Google-Cloud. That work is underway, separately, and will be pulled out of the RenderToolbox4 repository.



