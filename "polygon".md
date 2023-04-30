### Polygon without hole
`[ "polygon", "name", [x1, y1], [x2,y2],..., state ] ` <br>

Polygon with light gray fill, represents bodies of arbitrary shape.
- `"name"` not used
- `[x1, y1], [x2,y2],... `  any number of vertices to create the polygon
- `state` (optional) 

![image](https://user-images.githubusercontent.com/12987918/235371961-2da135d1-118d-4b2a-a5ce-b4dee2c94861.png)
```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "polygon", "name", [-1, 2], [0,3], [1,2],[0.5,1],[-0.5,1] ]
]
```

### Polygon with hole
`[ "polygon", "name", [[x11, y11], [x12,y12],...],[[x21,y21],[x22,y22],...], ..., state ] `

Polygon with light gray fill, represents bodies of arbitrary shape.
- `"name"` not used
- `[[x11, y11], [x12,y12],...] `  any number of vertices to create the main polygon
- `[[x21, y21], [x22,y22],...] `  any number of vertices to create a polygon that is subtracted from the main polygon (optional),  
- `state` (optional)

The orientation (clockwise or counterclockwise) of the inner polygons must opposite to the outer polygon. In fact, all contours are concatenated and the connecting lines are suppressed.

Multiple contours of the same orientation create a set of disjoint filled polygons.

#### Examples 

![image](https://user-images.githubusercontent.com/105876203/173606239-a6ded88d-ac0d-4a04-a8c7-2f61ff05c694.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "polygon", "name", [[1, 2], [2,3], [3,2],[2.5,1],[1.5,1]] ]
]
```

<img width="201" alt="Bildschirmfoto 2023-01-05 um 12 07 09" src="https://user-images.githubusercontent.com/105876203/210766164-5a1a45e0-47dc-47c9-a356-3951d99ed963.png">

```
[
  [ "grid", "","", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "polygon", "name", [[-2,-2],[0,2],[2,-2]], [[-0.5,0], [0.5,0], [0.5,-1.5],[-0.5, -1.5]] ]
]
```

<img width="254" alt="Bildschirmfoto 2023-01-05 um 12 22 08" src="https://user-images.githubusercontent.com/105876203/210768807-138811a3-2952-4317-895d-3ecc71ff8d90.png">

```
[
  [ "grid", "","", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "polygon", "name", [[0, 2], [2,4], [4,2],[4,0],[0,0]], [[1,-1], [1, 2], [3,2], [3,-1]] ]
]
```

### Rounded Polygon

Utilizing Maxima within the STACK environment, a rounded segment can be seamlessly integrated into the polygon by generating a list and appending it to the existing polygon structure.

![image](https://user-images.githubusercontent.com/105876203/212092587-dcb8aa83-1331-4c87-af28-06ab2ed7d1e0.png)

```
HK: makelist([-1,0]+[2*cos(phi), 2*sin(phi)], phi, (3*pi)/2, pi/2, -pi/20);

initdata: [
  [ "grid", "","", -5,5,-4,5, 50 ],
  [ "polygon", "name", append([[-1, 2], [4,2], [4,-2],[-1,-2]], HK), [[-1,1],[-1,-1],[2,-1],[2,1]] ]
];
init: stackjson_stringify(initdata);
```
