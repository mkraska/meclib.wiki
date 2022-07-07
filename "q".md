`[ "q", "q1","q2", [x1, y1], [x2,y2], q1, q2, phi, state ]` 


Line load.
- `"q1","q2"` labels, in latex math mode.
- `[x1, y1]` start point
- `[x2, y2]` end point
- `q1, q2` height values
- `phi` angle of force direction from vertical to baseline, in °
- `state` (optional, default: `"locked"`) `"locked"`, `"hide"` or `"show"`. If missing, object can't be switched interactively.

### Example

![image](https://user-images.githubusercontent.com/12987918/167251790-e9169553-6de5-4fbf-a978-247f2d946d26.png)

![image](https://user-images.githubusercontent.com/105876203/173606834-abea543b-8a7b-4780-a723-8f95f65b4e90.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "q", "q1","q2", [1, 1], [4,1], 1, 2, 0 ]
]
```

How to generate [[Feedback for line loads]]