`[ "fix1", "name", [x, y], angle, state ]`


floating bearing with label, horizontal base line for angle = 0

- `"name"` label, typeset in MathJax math mode.
- `[x, y]` pivot point
- `angle `angle counter-clockwise from horizontal direction, in °
- `state` (optional, default: `"locked"`) `"hide"` or `"show"`. If missing, object can't be switched interactively.

See [[Feedback for "fix1"]] for feedback functions in free body diagrams.

![image](https://user-images.githubusercontent.com/105876203/177611457-16a3e090-e360-44b8-a57f-68a11d559ef9.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "fix1", "name", [2, 2], 0 ],
  [ "label", "pivot point", [1.4,2.3] ]
]
```