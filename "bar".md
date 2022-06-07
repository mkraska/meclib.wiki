`[ "bar", "<name>", [x1, y1], [x2, y2], state ]` 

![Bar_locked](https://user-images.githubusercontent.com/105876203/172454573-0a4e452a-e0d4-449a-901d-9cf936ca1e66.JPG)

bar, thick black line with hinge points (nodes) at the ends. The label is placed next to the center of the line on the left side if seen from point 1 to point 2. 

try it yourself: https://jsfiddle.net/ks5yaqzn/19/
- `"<name>"` label text, typeset in text mode
- `[x1, y1], [x2, y2] ` start and end point
- `state` (optional, default: `"locked"`) can be `"hide"` or `"show"`. If locked, object can't be switched interactively.