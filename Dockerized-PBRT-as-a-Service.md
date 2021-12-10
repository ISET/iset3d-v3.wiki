Currently, the Docker image for pbrt-v4-gpu(\*) is over 8GB, largely due to the Nivida layers. That means a startup time of around 20 seconds, even on a fast machine. To avoid excessive overhead in sessions that require multiple renders, we are developing a system where the pbrt docker image is launched as a persistent container, that can be called via "docker exec" to run pbrt render multiple times. Right now this is in the dockerDev branch of iset3d-v4.

Further, we have also added the capability to use a pbrt-v4-gpu Docker image remotely.

To do this, we have undertaken the following:

*   Add a non-ending task to the pbrt docker container, so it won't exit
*   Give it a per-user container name, so it can be called again by that user
*   Uplevel the volume mounts so that all of iset3d-v4/local is mounted, making a single container usable for multiple scenes
*   Add a dockerWrapper class with methods that will start a GPU container based on current GPU architecture and availability
*   ... as well as fall back to CPU rendering when no adequate GPU is found
*   ... replace the "guts" of piRender and its calls to piRunCommand with a .render() function
*   ... (separately) wrap appropriate paths with dockerWrapper.pathToLinux() for the Windows case.
*   Various not-quite-documented ways for generating a Docker image that can be accessed remotely.

TODO:

*   _only_ use the new architecture for render(). All other docker pbrt calls can still use local pbrt-v4-cpu. So far there doesn't seem to be a good reason to move them as -cpu loads quickly, and it would mean more work. But something to think about.
*   This means:
    *   Setting up a remote context for docker
    *   Exchanging keys
    *   Using rsync to sync the local folder to the remote
    *   Switching to the context prior to render & back after
    *   Using rsync to pull the results back
*   Actual container management!
    *   Remove prior instances if needed
    *   \[We do start new ones already\]
    *   Potentially houseclean when ??

ISSUES:

*   Probably quite a few rough-edges
*   pbrt-v4-gpu seems very brittle when it comes to updating any nvidia software (ouch!)
*   Do we ever need to have more than local mounted? What are the other use cases?

NOTES:

*   You'll need an ssh tunnel to the docker server, something like: [How to Set Up SSH Keys on Ubuntu 20.04 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-20-04)