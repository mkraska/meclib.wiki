`[ "force", "name", [x1, y1], [x2,y2], offset , state]` 

![image](https://user-images.githubusercontent.com/105876203/173431963-85096eee-e15a-4efd-b46b-1f891fc3d134.png)

the offset value in this picture is -10

try it yourself: https://jsfiddle.net/6orgcfwu/14/



force vector (blue arrow with blue label). In the active version, the vector has two control point for interactive modification. The tail point can be dragged to translate the arrow, the head point can be used to change direction and length. 

Doubleclick on the arrow deletes an active force vector. 
- `"name"` label, typeset in MathJax math mode (stars `*` are replaced by small spaces `\;`). For input to STACK, spaces are converted to stars.
- `[x1, y1], [x2,y2]` start and end point 
- `offset` (optional, default: 10 pixel) distance from start/end point to label text anchor in pixel. if `offset` is negative, the label is drawn at the tail, if positiv or not given the label is at the head of the arrow.
- `state` (optional, default: `"locked"`) can be set to `"active"`, then the force can be moved around interactively.

Active force objects snap to the grid (10 steps per grid unit) or to target objects (in order to make alignment easy). Yet, occasionally there are glitches in that a force object visually snaps to the object but returns co-ordinates based on grid snap. 

In these cases, parallelity checks may fail due to supposed misalignment. A remedy might be to do the parallelity check in Meclib instead on the Maxima (STACK) side.