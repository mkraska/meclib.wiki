`[ "dir", "name", [x,y], angle, offset, length]`


small arrow with label (indication of coordinate axes). 
- `"name"` label, typeset in MathJax math mode
- `[x,y]` start point
- `angle` arrow direction, counter-clockwise from x-axis, in °. 
- `offset` (optional, defaults to 10 pixels) distance from arrow to text anchor point in pixels. If `offset` < 0, then the label is placed at the tail of the arrow, otherwise at the head.
- `length` (optional, defaults to equivalent of 24 pixels), in standard grid units 

<img width="374" alt="Bildschirmfoto 2022-07-05 um 19 24 01" src="https://user-images.githubusercontent.com/105876203/177382765-d6616ba6-be0a-42c7-91f6-cd54f2550c02.png">

```
[
  [ "grid", "","", -5,5,-4,5, 50, [1,1], [0,0] ],
  [ "disp", "name", [2,1], 45, 10, 2],
  [ "point", "start point", [2,1] ],
  [ "angle1", "\\alpha", [2, 1], [3,1], 0.7, 45 ],
  [ "disp", "name", [-2,1], 45, -10, 2],
  [ "angle1", "\\alpha", [-2, 1], [-1,1], 0.7, 45 ]
]
```

