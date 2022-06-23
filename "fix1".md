`[ "fix1", "name", [x, y], angle, state ]`


floating bearing with label, support in vertical direction for angle = 0
- `"name"` label, typeset in MathJax math mode.
- `[x, y]` pivot point
- `angle` angle counter-clockwise from horizontal direction, in °
- `state` (optional, default: "locked") "hide" or "show". If missing, object can't be switched interactively.

See [[Feedback for "fix1"]] for feedback functions in free body diagrams.

![image](https://user-images.githubusercontent.com/105876203/175361623-669919ff-4530-401f-a1b5-a3f37d83c6d8.png)
```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [1,1], [0,0] ],
  [ "fix1", "", [2, 2], -45 ],
  [ "point", "pivot point", [2,2] ]
]
```
