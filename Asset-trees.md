
## Assets are represented in a tree class

The set of objects (shapes) and the transformations applied to those objects are stored in a tree.  The [@tree methods](https://github.com/ISET/iset3d/tree/master/external/matlab-tree) are part of the ISET3d distribution.

The tree representing a scene has four types of nodes (see piAssetCreate).  The two most important are

* **object** - Represents the data in a shape, such as a car
* **branch** - Represents the transforms that will be applied to everything below this node

We also include two special types of nodes

* **light** -  Yes, it represents information about a light source
* **marker** - A world coordinate we want to remember; usually to store a useful camera position

We use the methods in @tree to modify and search through the assets.

## Nodes

All of the scenes have a root node. The root is just a placeholder - we need to start somewhere. 

The object nodes are the leafs of the tree - there are no nodes below an object.  The parent node of an object node is a 'branch node' that describes the geometric transform that will be applied to the object.  (See the [asset transform page](Asset_transforms).)

The tree structure is simple, consisting of two cell arrays. Here is a very simple asset tree.

```
>> thisR.assets

ans = 

  tree with properties:

      Node: {3×1 cell}
    Parent: [3×1 double]
```
This tree has only three nodes.  Each node has a Parent, which is no more than an integer that indicates which node is its parent.

We illustrate examples of [asset trees in this page](Asset_tree_examples).

## Node naming

We use certain conventions to name the nodes in the tree.  First, every node has an ID.  The ID is used by the @tree class.  It only refers to the index of the node in the list of assets.

A **branch node** that contains the transforms will have a name like this

    XXXXID_nodeName_B

The name has four digits (e.g., 0031) followed by the string 'ID'.  The four digits are the node number in the @tree. 

Following the underscore, the nodeName tells us something about the object the transforms will be applied to. The '_B' at the end indicates that this is a branch node, not a leaf of the tree.  The redundancy in the naming is something we are not really proud of.

**Object nodes** represent the shapes. They are the leafs of the tree. They have this format

    XXXXID_YYY_nodeName_O

The four digits and 'ID' are the same. The object nodes have an extra three-digit number (YYY) that describes how this shape might be part of a bigger object. For example, the branch with the transforms might contain several components that are all part of a car.  In that case the **YYY_nodeName** part of the name might look like this

    001_fordCar, 002_fordCar, 003_fordCar ...

A **branch node** that contains the transforms applied to all of these objects might have the name 0012ID_fordCar_B.  This convention arises because of the way Blender exports information.  Once you read in the assets to an ISET3d @recipe, it is possible to rename the object nodes, without serious problems.  You must preserve the ID, but you can change the (YYY_nodeName) part to be anything.

Lights and marker nodes are leaves of the three.  

## Node structs

You can see what is in a node struct by running piAssetCreate.  For example

```
>> piAssetCreate('type','branch')

ans = 

  struct with fields:

               type: 'branch'
               name: 'branch'
               size: [1×1 struct]
              scale: [1 1 1]
        translation: [0 0 0]
           rotation: [4×3 double]
    concattransform: []
             motion: []

>> 
```
Or
```
>> piAssetCreate('type','object')

ans = 

  struct with fields:

               type: 'object'
               name: 'object'
    mediumInterface: []
           material: []
              shape: []
              index: []

>> 
```

## The marker node

This is a special construct that we use in combination with Blender.

When we are designing a scene in Blender, we place a Blender marker (hence the name) at positions we want to remember, say for later viewing the scene.  Blender exports these markers, and we read the marker positions and put them in the asset tree using piRead(). We can later find these positions and place the PBRT camera there to render.

```
>> piAssetCreate('type','marker')

ans = 

  struct with fields:

               type: 'marker'
               name: 'marker'
               size: [1×1 struct]
              scale: [1 1 1]
        translation: [0 0 0]
           rotation: [4×3 double]
    concattransform: []
             motion: []

>> 
```

