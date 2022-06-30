`[ "fix1", "name", [x, y], angle, state ]`


floating bearing with label, support in vertical direction for angle = 0
- `"name"` label, typeset in MathJax math mode.
- `[x, y]` pivot point
- `angle` angle counter-clockwise from horizontal direction, in °
- `state` (optional, default: "locked") "hide" or "show". If missing, object can't be switched interactively.

See [[Feedback for "fix1"]] for feedback functions in free body diagrams.

![image](https://user-images.githubusercontent.com/105876203/176690360-9b9c19ae-8ecc-4a46-bea5-df0d73d2ebd0.png)
```
[
    [ "grid", "x","y", -5,5,-4,5, 50, [1,1], [0,0] ],
    [ "fix1", "", [2, 2], -45 ],
    ["label", "pivot point", [1.5,2.25]]
]
```
