`[ "dim", "name", [x1, y1], [x2,y2], off ]` 


Linear dimension with label
- `"name"` label text, typeset in MathJax math mode (stars `*` are replaced by small spaces `\;`)
- `[x1, y1], [x2,y2]` reference points
- `off` offset of the actual annotation from the baseline defined by the reference points. Offset counts positive to the left side seen from point 1 to point 2. If zero, short end lines are drawn.

![image](https://user-images.githubusercontent.com/105876203/175359538-fb365433-2a71-4417-86b9-f1534fe349c7.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [1,1], [0,0] ],
  [ "dim", "name", [1, 2], [3,2], -1 ],
  [ "point", "1", [1,2] ],
  [ "point", "2", [3,2] ]
]
```