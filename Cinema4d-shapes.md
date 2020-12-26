[Back to Cinema4D](cinema4d)


### Spatial dimensions (setting the physical units)

Another step that has to be taken if you want to create your scene with the correct dimensions can be done by scaling down your entire scene to the size that you want, this can be achieved using a few different methods. One method you can use is by scaling all of your objects individually which you can do by holding down the **T key** and adjusting the size of the object with your mouse, if you want whole number when adjusting the size you can hold down the **shift key** at the same time. However if you would like to scale down your entire scene at the same time you can select all of the objects that you would like to scale down and drag them under one object which you make the **parent object**, that causes all of the objects under the parent object to scale down with the parent object if you change the size of it.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_parent_object.png">
</p>

### Positioning

Positioning objects in Cinema4d can be difficult if you wanted to shift the position of an entire scene for example however there are two easy methods to move objects. One method is by using the **parent-child hierarchy** explained in the paragraph above which can move the position of lots of objects at the same time which can be used if you want to raise the position of a group of objects for instance. This can be done by placing all the objects you want to move under a **parent object** and then editing the y coordinate of that object which would in turn move every child object along with it. One useful tool that can be used if you want to move one object to another is the **Transfer modelling tool**. This tool allows you to transfer the PSR (Position, Scale, Rotation) data of one object to another. It is very simple and efficient to use and it can be found under the ****tools tab**** at the top of the screen.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_transfer_tool.png">
</p>

### Extrude

One very useful function that can be used in Cinema4D which can instantly transform any kind of 2D vector into a 3D object. This tool can be used on lots of things such as a spline but will only work once it is given a child object to operate on. Once the 2D vector is a child object of the specified extrude option you have selected it will transform that spline or polygon.If your unsure of how to create parent-child hierarchy in Cinema4D you can refer to the first paragraph on this page about spatial dimensions. This tool is very useful for creating 3D objects out of any shapes you have made with a spline which is not available as one of the default 3D objects. The extrude tool can be found at the top of the screen and you can select from a variety of different options such as the lathe tool which rotates the spline around the y axis which can be used for creating objects such as vases and cups.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_extrude.png">
</p>

### Splines

Splines are a sequence of vertices connected by lines, lying in 3D space. The spline tool is another very useful component in Cinema4D which can be used to model very precise shapes or be brought forward to create specific 3D objects by using the extrude tool mentioned above. Splines can be created in a variety of different ways, one option is to create the spline free hand by using the spline pen, another option is to select one  of the default 2D vertices already there. Another use for the spline function is to be used with the extrude tool to create very complex 3D objects such as if you want a 3D version of a logo you can transfer the logo into Cinema4D and convert the 2D vertice into a spline and then extruding it. You can select the spline tool along the top of the screen to the left of the extrude button and hold to see the variety of options of how you can create the 2D shape you want.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_spline.png">
</p>

### Extrude Inner

One of the key features of the Cornell box is the hole in the top of it letting the light into the box. This can be easily done by selecting the top face of the box with the polygon tool and select the mesh button along the top of the screen and choose the extrude inner tool, then you can select the size of the hole you want to create in the top of the box.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_extrude_inner.png">
</p>

### Importing Objects

Importing complex 3D objects can be very useful for people just beginning to use Cinema4D and as a big time save because lots of the time there is already an obj file of the object you want to make which you can import into your scene with ease. First you must find the obj file of the object you are looking for online which may not always be there, then open the file with Cinema4D so you can access it. From there you can either create your scene around the object or copy and paste it into a scene you already have such as the Cornell box like in the image below.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_cornell_imports.png" width="250" height="235">
</p>

### Bevel Tool

The bevel tool is a very useful object in Cinema4D that can be used to smooth down edges. The bevel function can either be used by selecting the regular bevel tool by **right clicking** in edges mode after making the object editable using the **C key**, or the bevel deformer which can be found in the deformers section in the **create tab** at the top of the screen. While the bevel tool is used to smooth specific edges the bevel deformer can be used to smooth entire objects by making that object a child. The Bevel deformer can also be used to bevel certain edges if you use the **edge set selection** and and drop and drag it in to the options tab of the deformer. An important tip is that you should always bevel objects later in the creation of your scene because it can become messy and interfere with other subdivisions if added in earlier on.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_bevel_tool.png">
</p>

### Line Cut

The line cut tool is a very helpful tool within cinema4D which allows the user to cut specific polygons and create new polygons which can then be paired with tools like the extrude tool for example to create new 3D objects or modify preexisting ones. It can be accessed by **pressing k-k** or by **right-clicking** a specific polygon while in the polygon mode. Another method of cutting polygons if you want a more detailed cut is by taking a spline you have created and then project it onto the polygon you want to cut and **select a point** and **hold command** with the line cut to **project the shape** of the spine onto the polygon. If you have created multiple cuts on a polygon that you want to connect into one cut you can shift click all the polygons you want to fuse and then right click to **melt** the multiple polygons together.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_line_cut.png">
</p>

### Duplicate Tool

The duplicate tool is an essential tool in cinema4D which allows you to copy any object and paste it however many times you want. This allows the user to duplicate complex 3D objects to save lots of time and alter them all as one object instead of individually. It can be found by going to the **tools tab** at the top of the screen and selecting the **duplicate** option. Make sure before you select the duplicate tool before you select the object that you want to copy. You can then edit the settings of the duplication in the **bottom right** such as the copies and the rotation of the objects.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_duplicate_tool.png">
</p>

### Arrange Tool

Another useful tool that can be very helpful in certain cinema4d scenes is the arrange tool which arranges specified objects into certain positions together. The arrange tool has lots of applications such as efficiently lining up certain objects or arranging them into a cool pattern. To find the arrange tool go to the **tool tab** at the top of screen and select the **arrange** button underneath. Before using the arrange tool make sure you have selected all of the objects you want to arrange together by **shift clicking** on them. The arrangement of the objects can be edited in the bottom right if you have the arrange tool selected in the settings area in the **bottom-right** which allows you to edit things such as the rotation of the objects and the shape of the arrangement.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_arrange_tool.png">
</p>

### Joint Tool

The joint tool is a very unique tool in Cinema4D which allows the user to create joint between 3D objects. This has a large variety of applications when creating a scene such as for making life-like bodies and it can also be very helpful when creating animations of moving objects. The joint tool can be accessed from the drop down **character** menu on the top of the screen. When adding joints to edges make sure the snap tool is enabled by clicking the **magnet icon** on the left-hand side. When adding joints make sure **two points **are selected and **command-click**. To bind something to a joint go to the character tab then go to **commands** and press **bind**. After you have created the joint other geometry in the scene is still editable within the scene and if you return to **object mode** everything should still snap back to its original position.

<img src="https://github.com/isetcam/iset3d/wiki/images/c4d_joint_tool.png">
</p>

### Arcs

An arc is a key geometrical shape and within Cinema4D there are many ways to make them. One option when creating an arc in your scene is to extrude a spline which already has an arc which you made in spline mode by selecting the **curve spline pen** and then making the spline a child of the extrude tool. Another method is to take two edges from an object you want to add a curve to and then right click and use the **bevel tool** and increase the curve until you want the arc shape you desire. Once you have made either of the but you want an arced polygon instead of a 3-dimensional object they can be flattened into a polygon by editing the width in the **bottom-right.**

### Volume Builder

The volume builder 