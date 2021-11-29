Currently, the Docker image for pbrt-v4-gpu(\*) is over 8GB, largely due to the Nivida layers. That means a startup time of around 20 seconds, even on a fast machine. To avoid excessive overhead in sessions that require multiple renders, we are developing a system where the pbrt docker image is launched as a persistent container, that can be called via "docker exec" to run pbrt render multiple times. Right now this is in the dockerDev branch of iset3d-v4.

To do this, we have undertaken the following:

*   Add a non-ending task to the pbrt docker container, so it won't exit
*   Give it a per-user container name, so it can be called again by that user
*   Uplevel the volume mounts so that all of iset3d-v4/local is mounted, making a single container usable for multiple scenes
*   Add a dockerWrapper class with methods that will start a GPU container based on current GPU architecture and availability
*   ... as well as fall back to CPU rendering when no adequate GPU is found
*   ... replace the "guts" of piRender and its calls to piRunCommand with a .render() function
*   ... (separately) wrap appropriate paths with dockerWrapper.pathToLinux() for the Windows case.j

NOTE: To simplify the implementation, we _only_ use the new architecture for render(). All other docker pbrt calls still use pbrt-v4-cpu. So far there doesn't seem to be a good reason to move them as -cpu loads quickly, and it would mean more work. But something to think about.

TODO:

*   Better container management, including when to remove/restart

ISSUES:

*   Probably quite a few rough-edges
*   Do we ever need to have more than local mounted? What are the other use cases?