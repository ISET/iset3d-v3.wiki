
To get ready for ISET3D-V4 you need three things.

* docker pull camerasimulation/pbrt-v4-cpu

You need to make a special version of assimp for your computer.  Download from

* https://github.com/Zhenyi-Liu/assimp.git

Then, change to your directory and install this way

```
mkdir build
cd build
cmake
make
make install
```
Finally, we need the proper version of OpenExr libraries.  
To install this version of openexr on a Mac, you can

```
% Use this version openexr2.5.3:
%
% https://github.com/AcademySoftwareFoundation/openexr/archive/refs/tags/v2.5.3.zip
%
% To install, download and unzip and in a terminal run
%   mkdir build
%   cd build
%   cmake ../
%   make
%   make install
%
% Then go to ISET3d=v4/external/openexr and create the MEX file running
%
%   make
%
% This produces several mex files that we use for reading the rendered data
%
%  exrinfo.mexmaci64            exrreadchannels.mexmaci64
%  exrwritechannels.mexmaci64   exrread.mexmaci64
%  exrwrite.mexmaci64   
```
