
To get ready for ISET3D-V4 

* docker pull camerasimulation/pbrt-v4-cpu
* https://github.com/Zhenyi-Liu/assimp.git
* Make assimp on your computer

```
mkdir build
cd build
cmake
make
make install
```

We need the proper version of openexr, and to make the openexr mex files.

There is in external/openexr a set of files that are used to read exr data (exrXXX).  These are even compiled as mex files.  But to run on your computer, you must have the openexr library files installed.  The version of openexr that we can use is XXXXXX

To install this version of openexr on a Mac, you can

```
% OpenExr libraries are needed for the matlab openexr MEX file.
% The issue is caused by openexr version…, 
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
% Then go to ISET3d=v4/external/openexr and create the MEX file
%   make
%
% This produces several mex files that we use for reading the rendered data
%
%  exrinfo.mexmaci64            exrreadchannels.mexmaci64
%  exrwritechannels.mexmaci64   exrread.mexmaci64
%  exrwrite.mexmaci64   
```
