By combining the use of Docker containers on Linux servers, and (the vistalab version of) pbrt-v4 running on a GPU, we can use the version of pbrt-v4 required by ISET3d-v4 remotely. This assumes that some friendly person has actually set up a rendering server for you. Once you've found that person, fed them cookies, and gotten an account on their server, here is what needs to happen:

*   Currently all of this is in the dockerDev branch of iset3d-v4. So you need to do a checkout of it.
*   You need key-validated ssh access to the remote machine. (e.g. you need to be able to issue the command "ssh \<username>@\<machinename> and not get asked for a password. (In addition to connecting to the Docker daemon on the server, we use ssh credentials for the rsync of data files). \[Depending on your OS, this involves some version of ssh-keygen & ssh-copy-id\].
*   You need to create a Docker context that points at your ssh endpoint  
    This is done by running "docker context create --docker host=ssh://\<username@hostname> remote-render"
*   You need to know what the appropriate docker image is on the rendering server. That gets plugged in to the render settings.  For example, Vistalab users on the machine in our distinguished colleague's room has digitalprodev/pbrt-v4-gpu-ampere-mux
*   If you have different local & remote directories, usernames, or linux mount points, those need to get passed in to the dockerWrapper creation.  
    Help dockerWrapper is essential for making sure you have the right parameters.

If you get the parameters right, and the server is up and listening your renders should run there.

s\_demoChess is a sample script that creates many images from the ChessSet scene, and generates an illlustrative video.


## Matlab setprefs for executing piRender

To run on a particular machine using the Docker GPU version you set up a Matlab 'pref'.  The basic look is this

```
renderString = {'gpuRendering', true, ...
                'remoteMachine', <machine name>,...
                'renderContext', <docker context>,...
                'remoteImage',  'digitalprodev/pbrt-v4-gpu-ampere-mux', ...
                'remoteRoot',<homedir>, ...
                'remoteUser', uName, ...
                'localRoot', <for WSL>, ...
                'whichGPU', <#>};
setpref('docker', 'renderString', renderString);
```
## Setting up the ssh key

Many people who connect using ssh already have the first element of this - just a key.  So you don't need to do this, but in this example we did it told ssh-keygen not to overwrite what was there.

```
wandell % ssh-keygen 
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/wandell/.ssh/id_rsa): 
/Users/wandell/.ssh/id_rsa already exists.
Overwrite (y/n)? n
```

Then we need to copy the key for the machine we use.

```
wandell % ssh-copy-id wandell@<machine-name-here>
```

You will be asked for a password for that machine.  Ask Brian/Zheng/Dave for the machines we use.

