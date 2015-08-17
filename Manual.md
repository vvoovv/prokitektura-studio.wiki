## General notes
### Useful keys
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
Set a desired snapping type (*Vertex* is the most udeful)

* Load a desired collection of presets:

## Walls
### Starting a wall
Set the top view `NUM7` and orthographic projection `NUM5`.

Activating snapping `SHIFT` + `TAB` and setting snapping to vertices `CTRL` + `SHIFT` + `TAB` + `2` may be a useful step

Select a desired level in the list of levels

Set the 3D cursor to a desired location where the wall should begin. There are a number of ways to accomplish this task:
* Use left mouse button
* Enter desired coordinates in the properties panel `N`, **3D Cursor** section
* If the wall should be started from a Blender object (e.g. EMPTY), select the Blender object with the right mouse button and press `SHIFT` + `S` + `7`

Position the mouse cursor approximately at a desired location of the other end of the initial wall segment.

Press `E` to start the wall. The initial wall segment with movable end will appear.

Position the opposite end of the wall segment at the desired location. The opposite end is originally constrained to either X or Y axes. Press `X` or `Y` to toggle the constraint.

Press the left mouse button to fix the opposite end of the wall segment at the desired location.


### Extending the wall
Select a Blender EMPTY object at either open end of the wall with the right mouse button

Position the mouse cursor approximately at a desired location of the new end of the wall.

Press `D` to extend the wall. The new wall segment with movable end will appear. If the previous wall segment was parallel to either X or Y axes, the new wall segment will be perpendicular to the previous one and the end of the new wall segment will be constrained to either X or Y axes. Press `X` or `Y` to toggle the constraint.

Press the left mouse button to fix the end of the new wall segment at the desired location.

### Completing the wall
Select a Blender EMPTY object belonging to the wall

Press `Q` to complete the wall