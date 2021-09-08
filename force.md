`[ "force", "name", [x1, y1], [x2,y2], offset , state]` 

force vector (blue arrow with blue label). In the active version, the vector has two control point for interactive modification.
- `"name"` label, typeset in MathJax math mode
- `[x1, y1], [x2,y2]` start and end point 
- `offset` (optional, default: 10 pixel) distance from start/end point to label text anchor in pixel. if `offset` is negative, the label is drawn at the tail, if positiv or not given the label is at the head of the arrow. 
- `state` (optional, default: `"locked"`) can be set to `"active"`, then the force can be moved around interactively.