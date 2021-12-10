By combining the use of Docker containers on Linux servers, and pbrt-v4 running on a GPU, we can use the version of pbrt-v4 required by ISET3d-v4 remotely. This assumes that some friendly person has actually set up a rendering server for you. Once you've found that person, fed them cookies, and gotten an account on their server, here is what needs to happen:

*   Currently all of this is in the dockerDev branch of iset3d-v4. So you need to do a checkout of it.
*   You need key-validated ssh access to the remote machine. (e.g. you need to be able to issue the command "ssh \<username>@\<machinename> and not get asked for a password. (In addition to connecting to the Docker daemon on the server, we use ssh credentials for the rsync of data files). \[Depending on your OS, this involves some version of ssh-keygen & ssh-copy-id\].
*   You need to create a Docker context that points at your ssh endpoint  
    This is done by something like "docker context create --docker host=ssh://\<username@hostname> remote-render
*   You need to know what the appropriate docker image is on the rendering server. That gets plugged in to the render settings.  
    For Vistalab users this is digitalprodev/pbrt-v4-gpu-mux
*   Use "help dockerWrapper" to get a sense of the parameters you'll need to provide for the remote rendering.
*   If you have different local & remote directories, usernames, or linux mount points, those need to get passed in to the dockerWrapper creation.

(something is surely missing)

At this point, your renders might well run on the remote GPU

(add in the other stuff that I've forgotten)