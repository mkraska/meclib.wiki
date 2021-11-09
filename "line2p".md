`[ "line2P", "label", [x1,y1], [x2,y2], f ]`

line with two draggable points, meant for [[Mohr's circle]] construction. 

The object returns a list of scaled co-ordinates `[ [x1,y1], [x2,y2] ]` to the `names` input field.

- `label` label for the line
- `[x1,y1]`, `[x2,y2]` initial locations of the control points (in scaled units)
- `f` scale factor for grid units

See also [["circle2p"]] for draggable line and [["grid"]] for grid scaling.