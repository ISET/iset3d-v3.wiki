While the overall data management and some computations are managed by Matlab, the critical rendering code for is the physically based ray tracing program (PBRT, version 2) that Andy Lin and Trisha Lian modified. Trisha is now converting the modifications to run with Version 3.

Installation and compilation of this code is challenging.  To insure that users can run PBRT-V2 on any platform, Andy, Trisha, Henryk Blasinski and Michael Perry created a docker container.  To run on any platform (we have tried Apple, Ubuntu, and Windows), you only need to have docker installed.

There are three small functions in Matlab that check that Docker is configured to run from your Matlab environment.  Their names express what they do.

**piDockerExists** - Does the docker command exist on your path?

**piDockerTest** - Can we run a small docker container (Hello World!)

**piDockerConfig** - On some systems (notably the Apple platform), bringing up Matlab by clicking on an icon does not run the user's standard terminal .bashrc or .bash_profile script.  This script generally contains critical information for docker to run.  Consequently, if you bring up Matlab through the terminal docker will run from the Matlab prompt.  But if you bring up Matlab by clicking on an icon, it may not.  This configuration script sets the docker environmental variables, as near as we can tell, for most configurations.


