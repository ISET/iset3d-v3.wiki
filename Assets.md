* **tls_assets.mlx**
* **t_assets.m**

The livescript and script above contain many examples of reading and modifying the assets in a scene.  Please refer to those scripts for specific information.  Please note that t_

## Overview

Assets refer to the meshes that represent objects in the scene.  A mesh might represent a car, or a part of car.  It might be a simple sphere, a table, a person, and so forth.  

We represent the assets within the rendering recipe in the slot **thisR.assets**.  The assets are stored as a class tree.  Each tree has a root and all of the assets are stored under the root of the tree.

The methods for managing the tree class are part of the ISET3d software (see the external/matlab-tree directory). The asset tree stores multiple Nodes and each Node also has a Parent. The nodes are of two types.  Some contain an asset itself (meaning information about its mesh and material properties).  These are the leafs.  Other nodes contain information about the position, rotation, and scale of the asset.  When we change some properties of an asset, say where it is in the scene, we do so by inserting a translation, rotation or scale node in the proper place within the asset tree.  When we change the material properties of an asset, we find the name of its material (stored in the leaf) and adjust the material representation.  The material representations are stored in a separate slot within the recipe (**thisR.materials**). 

There are a number of methods that specifically help visualize the asset tree.  You can see all of the asset slots and methods by typing thisR.assets<TAB>, as usual.  Those are described in separate wiki pages.  Two of particular help for visualization are thisR.assets.showUI and thisR.assets.show.  But note:  There are many methods and properties.



