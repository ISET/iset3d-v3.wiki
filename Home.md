Welcome to the pbrt2ISET wiki!

The utilities here are designed to help us compute starting from a PBRT scene file to produce an ISET scene or optical image (OI) representation. 

The premise is that we have a PBRT scene file that has some initial general blocks, a WorldBegin/WorldEnd block.  There are utilities that enable us to read and edit parameters and blocks in that file.

The utilities then build a system command that will invoke the docker image pbrt-v2-spectral along with 

1. A lens file or pinhole model
2. A microlens specification (number of pinhole parameters)

The docker run command is invoked (system(cmd)).  The data are then gathered up and placed in an ISET structure that can be used for simulating different sensor models.

Some small examples will be in included here, and more extensive examples in rtbScenes.

The difference between these functions and the RenderToolbox4 functions concern the starting point.  The RTB methods start with OBJ and MTL files, import them using the mexximp tools, modify them using the utilities there, sweep out across parameters to create Conditions files and Mapping files, and finally write out the mexximp representation into a sequence of PBRT specific renderings.  That is a much more complicated and elaborate task.

The routines here are simpler because we begin with PBRT-V2 files (in the future PBRT-V3) and we don't concern ourselves with the Conditions and Mappings just yet.  We will loop in the future, but not now.

Along with this repository, we are going to start one that helps us do this processing in Alibab-Cloud and Google-Cloud. That work is underway, separately, and will be pulled out of the RenderToolbox4 repository.



