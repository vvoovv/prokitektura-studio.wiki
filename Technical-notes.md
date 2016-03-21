### Custom attributes for an EMPTY object of the wall

Custom attribute | Meaning
--- | ---
l | The attribute defines if the EMPTY is located on the left (1)  or on the right (0) relative to the wall direction


### Material management
Requirements:
* Copy materials from one hierarchy of Blender objects to selected hierarchies of Blender objects (e.g. from one window to selected windows)
* Perform material conversion: between Cycles photorealistic, Cycles ton with Freestyle, Blender Internal, etc
* Assign material from previously loaded item (the name of the parent Blender object must be kept for that)

### Profile along a path
How to create a deformable profile along a path defined by control points in a horizontal plane.

A profile template should be located in the XZ plane. Each control point of the path corresponds to zero point in the coordinate system of the template. Then the profile for each control point can be controlled by two shape keys.

The first shape key with value of 1 scales up the profile along \<x\> axis with the scale factor of 2.

The second shape key with the value of 1 scales up the profile along \<x\> axis with the scale factor of sqrt(2) and rotates the profile by 45 degrees around \<z\> axis.

Suppose, we need to position a point of the profile with default coordinates \<x0\>,0 at the position \<x\>,\<y\> relative to the control point. Then we need to set the following values of the shape keys:

The first shape key: t = (\<x\>-\<x0\>)/\<x0\>

The second shape key: t = \<y\>/\<x0\>