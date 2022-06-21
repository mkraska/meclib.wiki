`[ "circle2p", "label1","label2", [x1,y1],[x2,y2], f ]`


try it yourself: https://jsfiddle.net/ks5yaqzn/36/

circle with two draggable perimeter points, meant for [[Mohr's circle]] construction.

The object returns a list of scaled co-ordinates `[ [x1,y1], [x2,y2] ]` to the `names` input field.

- `label1`, `label2` labels for the two control points
- `[x1,y1]`, `[x2,y2]` initial locations of the control points (in scaled units)
- `f` scale factor for grid units (obsolete since 2022 04 25, because scaling for dynamic display is made by default).

See also [["line2p"]] for draggable line and [["grid"]] and [[Dynamic display of coordinates]] for grid scaling.

![image](https://user-images.githubusercontent.com/105876203/174867194-5b67443e-6f8b-4f4d-90fe-805414ab5470.png)

```
[
    [ "grid", "","", -5,6,-5,5, 50 ],
    [ "circle2p", "label1","label2", [-1,0],[1,0] ],
    [ "point", "1", [-1,0]],
    [ "point", "2", [1,0]]
]
```