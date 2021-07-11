
To get ready for ISET3D-V4 

* docker upll camerasimulation/pbrt-v4-cpu
* https://github.com/Zhenyi-Liu/assimp.git
* Make assimp on your computer

```
mkdir build
cd build
cmake
make
make install
```

We also need to install this for now.  Let's see if we can't avoid python as a requirement.
```
% ## python test
% python installation: https://docs.conda.io/en/latest/miniconda.html
% Install python 3.8 for matlab 2020 and above
% check version in matlab command window:
%          pe = pyenv; 
% Install python library for reading exr files, run this in terminal: 
%          sudo apt install libopenexr-dev # (ubuntu)
%          brew install openexr # (mac)
%          pip install git+https://github.com/jamesbowman/openexrpython.git
%          pip install pyexr
```