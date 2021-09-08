`[ "beam", "", [x1, y1], [x2,y2], r, state ]` 

`[ "beam", "<color1>","<color2>", [x1, y1], [x2,y2], r , state ]`

Rectangle with black border and light gray filling. The rectangle essentially is a thick line connecting two points. r is the radius (half width). More than two points (must be an even number of points) can be handled, in this case multiple rectangles are generated and merged into a single contour if they overlap. For non-merged overlapping beams use separate beam objects. `state` (optional) can be `"hide"` or `"show"`.
- `""` or `"<color1>","<color2>"` colors for the gradient filling. If empty, the default light gray filling is used. The gradient is tried to be in lateral direction if possible (only horizontal or vertical gradients are possible)
- `[x1, y1], [x2, y2]` start and end point. Multiple pairs of start and end points can be specified.
- 'r' radius (half width) of the beam
- `state` (default: `"locked"`) `"hide"` or `"show"`. If missing, object can't be switched interactively.
