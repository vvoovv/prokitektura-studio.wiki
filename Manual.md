## Installation
Install the latest version of Blender from [blender.org](http://www.blender.org/download/) if you don't have it yet.

Download the latest version of the addon from [here](https://github.com/vvoovv/prokitektura-studio/archive/master.zip) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_
* Press _Save User Settings_

It's recommended to check _Auto Run Python Scripts_ option, otherwise the add-on won't work. That can be done in the following way:
* _File → User Preferences... → File → Auto Execution_
* Press _Save User Settings_

## General notes

The main panel is located in the **Properties** area, at the bottom part of the **Scene** tab:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/main_panel.png)

A panel for settings of an active item is located in the **Properties** area, at the bottom part of the **Object** tab:

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/item_panel.png)

### Useful standard Blender keys
`Z` <br>
Toggle wireframe view

`T` <br>
Toggle the tools panel (the panel on the left side) display

`N` <br>
Toggle the properties panel (the panel on the rigth side) display

`NUM5` <br>
Switch between perspective and ortographic projections

`NUM7` <br>
View from the top

`NUM1` <br>
View from the front

`CTRL` + `NUM1` <br>
View from the back

`NUM3` <br>
View from the right

`CTRL` + `NUM3` <br>
View from the left

`SHIFT` + `S` <br>
Set the 3D cursor in a desired way (**Cursor to Active** is often used)

### Useful settings
* The properties panel `N`, **Display** section:<br>
uncheck **Relationship Lines**

* `CTRL` + `SPACE` <br>
hide a 3D manipulator widget

* `SHIFT` + `TAB` <br>
Toggle snapping for transformation.

* `CTRL` + `SHIFT` + `TAB` <br>
Set a desired snapping type (*Vertex* is the most useful)

* Load a desired collection of presets:

## Wall
### Starting a wall
Set the top view `NUM7` and orthographic projection `NUM5`.

Activating snapping `SHIFT` + `TAB` and setting snapping to vertices `CTRL` + `SHIFT` + `TAB` + `2` may be a useful step

Select a desired level in the list of levels

Set the 3D cursor to a desired location where the wall should begin. There are a number of ways to accomplish this task:
* Use left mouse button
* Enter desired coordinates in the properties panel `N`, **3D Cursor** section
* If the wall should be started from a Blender object (e.g. EMPTY), select the Blender object with the right mouse button and press `SHIFT` + `S` + `7`

Position the mouse cursor approximately at a desired location of the opposite end of the initial wall segment.

Press `CTRL` + `E` to start the wall. The initial wall segment with the movable end will appear.

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/cursor_above_1.png)
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/cursor_above_2.png)
<br>The mouse cursor is above the 3D cursor. The resulting initial wall segment.
***
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/cursor_below_1.png)
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/cursor_below_2.png)
<br>The mouse cursor is below the 3D cursor. The resulting initial wall segment.
***
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/cursor_left_1.png)
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/cursor_left_2.png)
<br>The mouse cursor is to the left from the 3D cursor. The resulting initial wall segment.
***
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/cursor_right_1.png)
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/cursor_right_2.png)
<br>The mouse cursor is to the right from the 3D cursor. The resulting initial wall segment.
***

Position the opposite end of the wall segment at the desired location. The opposite end is originally constrained to either X or Y axes. Press `X` or `Y` to toggle the constraint.

Press the left mouse button to fix the opposite end of the wall segment at the desired location.


### Extending the wall
Select a Blender EMPTY object at either open end of the wall with the right mouse button

Position the mouse cursor approximately at a desired location of the new end of the wall.

Press `E` to extend the wall. The new wall segment with movable end will appear. Initially the new wall segment is perpendicular to the original one.

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/extending_1.png)
![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/extending_2.png)
<br>Extending the wall.
***

Press the left mouse button to fix the end of the new wall segment at the desired location.

### Completing the wall
Select a Blender EMPTY object belonging to the wall

Press `Q` to complete the wall

### Attaching a wall to an existing wall
Select a Blender EMPTY object located in the middle of the wall segment, to which you would like to attach a wall. Position the mouse cursor at the appropriate side relative to the selected wall segment. Press `E`. The attached wall will appear. Position it at the desired location and press the left mouse button to fix the location. The free end of the attached wall becomes movable. Press the left mouse button to fix the end of the attached wall segment at the desired location.

### Connecting an attached wall with another wall
Select:

1. a Blender EMPTY object located in the middle of the wall segment, to which you would like to connect an attached wall;
1. a free end of the attached wall

Press `Q`. The attached wall will be connected perpendicularly to the target wall segment.


## Floor

A floor can be created only for one or more wall parts created in advance

### A floor for a single wall
Select a Blender EMPTY object belonging to the wall.

Press `CTRL` + `F` to create a floor for the wall. Alternatively you can press **Make a floor for the wall** button in the **Prokitektura** panel located in the **Properties** area, at the bottom part of the **Object** tab.

Use the following operations for complex cases, e.g. a common floor for two or more walls

### Starting a floor
Select a Blender EMPTY object belonging to a wall.

Press `F` to start the floor.

### Continuing the floor

Select another Blender EMPTY object belonging to a new wall or to the same one as the previously selected Blender EMPTY object. For the latter case the Blender EMPTY objects need not to be adjacent.

Press `F` again to continue the floor for the selected Blender EMPTY object. Blue outline for the floor will be drawn. If the selected Blender EMPTY object belongs to the same wall as the previously selected Blender EMPTY object and the those two Blender EMPTY objects are not adjacent, the points located between them will be included to the floor automatically.

![](https://raw.githubusercontent.com/wiki/vvoovv/prokitektura-studio/images/floor_outline.png)
<br>Blue floor outline before finishing the floor which is composed of two walls.
***

### Finishing the floor
Select a Blender EMPTY object that was already included to the floor before or just keep a Blender EMPTY object selected.

Press `F` again to finish the floor. The blue outline will disappear and a polygon for the floor will be created.