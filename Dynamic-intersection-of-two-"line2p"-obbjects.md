How to make a [["crosshair"]] snap to the intersection point of two [["line2p"]]?

![image](https://user-images.githubusercontent.com/12987918/183285669-2ca2aef9-8ce6-4814-8ede-1eaa86c9266b.png)

[This example on jsfiddle](https://jsfiddle.net/1k95f2qd/9/)

This is the object specification:
```
[
    [ "grid", "","", -1,8,-1,6, 40, [1,1], [2,2] ],
    ["line2p","1",[5.7,0.7],[4.7,1.8],1],
    ["line2p","2",[-0.3,1.5],[2.7,2.4],1],
    [ "crosshair", "", [1,1] ]
]
```

Add the following at the end of the meclib code:

```
var sect = board.create('intersection', [objects[1].g, objects[2].g, 0]);
targets.push(sect)
objects[3].p.setAttribute({snapToPoints:true})
```

1. Intersection is created between the line objects
2. Intersection is appended to the `targets` list (objects to whom control points snap)
3. The control point of the crosshair is set to snap to points (default snapping is only to lines).