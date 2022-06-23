`[ "fix12", "name", [x, y], angle, state ]`


fixed bearing with label, horizontal base line for angle = 0

- `"name"` label, typeset in MathJax math mode.
- `[x, y]` pivot point
- `angle `angle counter-clockwise from horizontal direction, in °
- `state` (optional, default: `"locked"`) `"hide"` or `"show"`. If missing, object can't be switched interactively.

See [[Feedback for "fix12"]] for feedback functions in free body diagrams.

![image](https://user-images.githubusercontent.com/105876203/175362079-e093f104-6bc2-4206-b32f-fa89644e2f4f.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "fix12", "name", [2, 2], 0 ],
  [ "point", "pivot point", [2,2] ]
]
```
