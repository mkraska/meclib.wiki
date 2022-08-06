`[ "polygon", "name", [x1, y1], [x2,y2],... , state] `



Polygon with light gray fill, represents bodies of arbitrary shape
- `"name"` not used
- `[x1, y1], [x2,y2],... `  any number of vertices
- `state` (optional)


![image](https://user-images.githubusercontent.com/105876203/173606239-a6ded88d-ac0d-4a04-a8c7-2f61ff05c694.png)

### Example

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "polygon", "name", [1, 2], [2,3], [3,2],[2.5,1],[1.5,1] ]
]
```