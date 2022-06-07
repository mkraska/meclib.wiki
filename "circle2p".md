`[ "circle2p", "label1","label2", [x1,y1],[x2,y2], f ]`

![image](https://user-images.githubusercontent.com/105876203/172459450-60b24c41-b2d5-4822-887e-09ca273e863f.png)

try it yourself: https://jsfiddle.net/ks5yaqzn/36/

circle with two draggable perimeter points, meant for [[Mohr's circle]] construction.

The object returns a list of scaled co-ordinates `[ [x1,y1], [x2,y2] ]` to the `names` input field.

- `label1`, `label2` labels for the two control points
- `[x1,y1]`, `[x2,y2]` initial locations of the control points (in scaled units)
- `f` scale factor for grid units (obsolete since 2022 04 25, because scaling for dynamic display is made by default).

See also [["line2p"]] for draggable line and [["grid"]] and [[Dynamic display of coordinates]] for grid scaling.