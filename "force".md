`[ "force", "name", [x1, y1], [x2,y2], offset , state]` 





force vector (blue arrow with blue label). In the active version, the vector has two control point for interactive modification. The tail point can be dragged to translate the arrow, the head point can be used to change direction and length. 

Doubleclick on the arrow deletes an active force vector. 
- `"name"` label, typeset in MathJax math mode (stars `*` are replaced by small spaces `\;`). For input to STACK, spaces are converted to stars.
- `[x1, y1], [x2,y2]` start and end point 
- `offset` (optional, default: 10 pixel) distance from start/end point to label text anchor in pixel. if `offset` is negative, the label is drawn at the tail, if positiv or not given the label is at the head of the arrow.
- `state` (optional, default: `"locked"`) can be set to 
   - `"active"`, then the force can be moved around interactively, or
   - `"silent"`, then the infobox with the coordinates is suppressed.

Active force objects snap to the grid (10 steps per grid unit) or to target objects (in order to make alignment easy). Yet, occasionally there are glitches in that a force object visually snaps to the object but returns co-ordinates based on grid snap. 

In these cases, parallelity checks may fail due to supposed misalignment. A remedy might be to do the parallelity check in Meclib instead on the Maxima (STACK) side.

### Example

![image](https://user-images.githubusercontent.com/12987918/180431790-0c5d1aa3-9ffd-4f8b-8d32-2c9347acce81.png)

```
[
 [ "grid", "x","y", -4,6,-4,5, 50, [10,10], [0,0] ],
 [ "force", "F_1", [2, 1], [4,1], -20],
 [ "force", "F_3", [2, 2], [4,3], 10, "silent"],
 [ "force", "F_2", [2, 2], [3,2], 10, "active" ]
]
```