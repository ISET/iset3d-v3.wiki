
## Assets are represented in a tree class

The set of objects (shapes) and the transformations applied to those objects are stored in a tree.  The @tree methods are part of the ISET3d distribution.

The tree representing a scene has four types of nodes (see piAssetCreate).  These are

* object - Represents the data in a shape, such as a car
* branch - Represents the transforms that will be applied to everything below this node
* light -  You guess
* marker - An world coordinate we want to remember; usually to look up the camera position

We use the methods in @tree to modify and search through the assets.

## Asset names

We use some standard conventions to name the nodes in the tree.

A branch node that contains the transforms will have a name like this:

    XXXXID_nodeName_B

The name has four digits (e.g., 0031) followed by the string 'ID'.  The four digits are the node number in the tree. 

Following the underscore, there is a name that tells us something about the object the transforms will be applied to. Then '_B' at the end indicates that this is a branch node, not a leaf that would represent the data in a shape.

Object nodes represent the shape.  They have 
%
%   XXXXID_YYY_nodeName_O
%
% The same ID numbering.  But there is an extra three-digit number (YYY) 
% that says which part this is within the node name.  So the top might
% be car, and the car might have 001_car, 002_car, ... and so forth.
% 
