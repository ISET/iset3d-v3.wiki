## Asset transforms

The asset tree includes definitions of the shapes and the transforms that position, rotate, and scale these shapes.  The information about the transformations is contained in the 'branch' nodes of the tree.  The transformations specified in each branch node apply to all of the objects beneath that branch node in the tree.

For a tutorial script on using transforms see t_piIntro_transforms.m

## Transform node structs

(The examples here follow the script t_piIntro_transforms.)

Here is an example of a branch node that specifies the transformations that will be applied to a cube.  The cube is defined by its six sides.  So underneath this branch node there are 6 different object nodes.  We can see the simple organization of the asset true for this colored cube using the command `**thisR.show;**`

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/treeCubeObject.png" width="500" height="281">
</p>

General comments.  Define the entries and the cell arrays in the node.

### Translations

### Rotations 

### Scale

### Sequencing the operations





