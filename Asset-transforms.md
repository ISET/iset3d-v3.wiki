## Asset transforms

The asset tree includes definitions of the shapes and the transforms that position, rotate, and scale these shapes.  The information about the transformations is contained in the 'branch' nodes of the tree.  The transformations specified in each branch node apply to all of the objects beneath that branch node in the tree.

For a tutorial script on using transforms see t_piIntro_transforms.m

## Transform node structs

(The examples here follow the script t_piIntro_transforms.)

We are working with a very simple scene of a colored cube. `thisR = piRecipeDefault('scene name','coloredCube');`

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/sceneColoredCube.png" width="765" height="498">
</p>

The cube is defined by its six sides that are each defined in the leaf of a tree.  The 6 sides are all underneath a branch node. We can visualize the tree organization with the command `thisR.show;`

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/treeCubeObject.png" width="557" height="444">
</p>

Clicking on one of the nodes in the image prints the node struct into your command window.  Here is the result of clicking on the 0003ID_Cube_B node

```
--------Selected Node-----------
  struct with fields:

               type: 'branch'
               name: '0003ID_Cube_B'
               size: [1×1 struct]
              scale: {[1.0000 1.0000 1.0000]}
        translation: {[3×1 double]}
           rotation: {[4×3 double]}
    concattransform: []
             motion: []
         transorder: 'TRS'
```

We can read the node from the tree with a thisR.get() command.  To read a node, we can use either the whole name - including the ID - or just the part of the name after the 'XXXXID_' string.

```
nodeName = 'Cube_B';    % Notice that this is the part after the XXXXID_ component of the name.
thisNode = thisR.get('asset',nodeName);
```

Please notice that the name of the node was specified WITHOUT using the ID.  The value of the ID of the node change as we edit the recipe.  But the part after the ID should say the same.

The branch nodes containing the transforms specify multiple translations, rotations and scales.  The parameters for each of these is stored in a cell array with the corresponding name.

The nodes also specify the order of these operations in the slot 'transorder'.  When we write out the PBRT file we read the transorder slot string and we write out the relevant transformation (S for scale, T for translate, R for rotate).   The first scale uses the parameters in the first cell array entry of scale, and so forth.  Just like you would do it.

### Translations

### Rotations 

### Scale

### Sequencing the operations





