`[ "wall", "name", [x1, y1], [x2,y2] , angle]` 


Normal line with thin hatching at left side, specified by start and end point. 
- `"name"` not used
- `[x1, y1], [x2,y2]` start and end point
- `angle` angle in ° of the hatch lines from the base line(usually +45/-45).

![image](https://user-images.githubusercontent.com/105876203/176251010-03942109-6934-423e-8978-b11791235639.png)


```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "wall", "name", [1, 2], [4,2] , -45],
  [ "point", "1", [1,2],8 ],
  [ "point", "2", [4,2],7 ]
]
```