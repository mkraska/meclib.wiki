`[ "q", "q1","q2", [x1, y1], [x2,y2], q1, q2, phi, state ]` 

![image](https://user-images.githubusercontent.com/105876203/173606834-abea543b-8a7b-4780-a723-8f95f65b4e90.png)

try it yourself: https://jsfiddle.net/swur5gbn/39/

Line load.
- `"q1","q2"` labels, in latex math mode.
- `[x1, y1]` start point
- `[x2, y2]` end point
- `q1, q2` height values
- `phi` angle of force direction from vertical to baseline, in °
- `state` (optional, default: `"locked"`) `"locked"`, `"hide"` or `"show"`. If missing, object can't be switched interactively.

![image](https://user-images.githubusercontent.com/12987918/167251790-e9169553-6de5-4fbf-a978-247f2d946d26.png)

How to generate [[Feedback for line loads]]