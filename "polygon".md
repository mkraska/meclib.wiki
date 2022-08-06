`[ "polygon", "name", [x1, y1], [x2,y2],... , state] `



Polygon with light gray fill, represents bodies of arbitrary shape
- `"name"` not used
- `[x1, y1], [x2,y2],... `  any number of vertices
- `state` (optional)

### Examples

![image](https://user-images.githubusercontent.com/105876203/173606239-a6ded88d-ac0d-4a04-a8c7-2f61ff05c694.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "polygon", "name", [1, 2], [2,3], [3,2],[2.5,1],[1.5,1] ]
]
```

![image](https://user-images.githubusercontent.com/12987918/183239821-170da459-3db0-4a4d-9f02-03bac744b2c0.png)

```
[
  [ "grid", "","", -1,4,-1,4, 40 ],
  [ "polygon", "name", [0,0 ], [3,0], [3,3],[2,2],[2,1], [1,1], [1,2], [2,2], [3,3], [0,3] ],
]
```