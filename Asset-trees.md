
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

A ** branch node** that contains the transforms will have a name like this:

    XXXXID_nodeName_B

The name has four digits (e.g., 0031) followed by the string 'ID'.  The four digits are the node number in the tree. 

Following the underscore, there is a name that tells us something about the object the transforms will be applied to. Then '_B' at the end indicates that this is a branch node, not a leaf that would represent the data in a shape.

**Object nodes** represent the shape.  They have this format

    XXXXID_YYY_nodeName_O

The four digits and 'ID' are the same. The object nodes have an extra three-digit number (YYY) that describes how this shape might be part of a bigger object. For example, the branch with the transforms might contain several components that are all part of a car.  In that case the **YYY_nodeName** part of the name might look like this

    001_windshield, 002_tire, 003_trunk ...

The branch with the transforms might have the name 0012ID_Ford_B


