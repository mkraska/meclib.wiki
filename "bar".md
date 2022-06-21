`[ "bar", "<name>", [x1, y1], [x2, y2], state ]` 

bar, thick black line with hinge points (nodes) at the ends. The label is placed next to the center of the line on the left side if seen from point 1 to point 2. 

try it yourself: https://jsfiddle.net/ks5yaqzn/19/
- `"<name>"` label text, typeset in text mode
- `[x1, y1], [x2, y2] ` start and end point
- `state` (optional, default: `"locked"`) can be `"hide"` or `"show"`. If locked, object can't be switched interactively.

![image](https://user-images.githubusercontent.com/105876203/174862237-9e721b5e-9250-4770-9723-f23c1b12af93.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "bar", " ", [1, 1], [4, 1] ],
  [ "point", "1", [1,1]],
  [ "point", "2", [4,1]]
]
```

