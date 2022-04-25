`[ "circle2p", "label1","label2", [x1,y1],[x2,y2], f ]`

circle with two draggable perimeter points, meant for [[Mohr's circle]] construction.

The object returns a list of scaled co-ordinates `[ [x1,y1], [x2,y2] ]` to the `names` input field.

- `label1`, `label2` labels for the two control points
- `[x1,y1]`, `[x2,y2]` initial locations of the control points (in scaled units)
- `f` scale factor for grid units (obsolete since 2022 04 25, because scaling for dynamic display is made by default).

See also [["line2p"]] for draggable line and [["grid"]] and [[Dynamic display of coordinates]] for grid scaling.