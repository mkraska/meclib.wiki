`[ "angle", "name", [xc, yc], [xs,ys], radius, angle ] `

angular dimension consisting of two radial lines, arc and label. 

### Right Angle

`[ "angle", ".", [xc, yc], [xs,ys], radius, (-)90 ] `

symbol for right angle (dot inside arc)


![image](https://user-images.githubusercontent.com/105876203/174659026-3c2fa9a5-f734-47e9-9e55-83923fa9dca4.png)

```     
[  
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  ["angle", ".", [2,-2],[3,-2],0.4,90],
  ["point", "C", [2,-2]],
  ["point", "S", [3,-2]]
]
``` 
<br><br>

### Single Arrow Angle

`[ "angle1", "name", [xc, yc], [xs,ys], radius, angle ] `

version with single arrow

![image](https://user-images.githubusercontent.com/105876203/174660229-488b0663-2e8e-4383-9171-1a67a2276179.png)

```
[  
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  ["angle1", ".", [2,-2],[3,-2],0.4,45],
  ["point", "C", [2,-2]],
  ["point", "S", [3,-2]]
]
```

<br><br>

### Two Arrows Angle

`[ "angle2", "name", [xc, yc], [xs,ys], radius, angle ]` 

version with two arrows

![image](https://user-images.githubusercontent.com/105876203/174659932-45555f93-0f85-40d9-9615-6a05a094e9a3.png)

```
[  
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  ["angle2", ".", [2,-2],[3,-2],0.4,60],
  ["point", "C", [2,-2]],
  ["point", "S", [3,-2]],
  ["point", "R", [2.4,-2]]
]

```
<br><br>


- `"name"` label text, typeset in MathJax math mode
- `[xc, yc]` center point
- `[xs,ys]` end point of radial baseline 
- `angle` angle in °, counterclockwise from base line.

![image](https://user-images.githubusercontent.com/12987918/174116659-71c2ec29-16c0-4073-8d5a-99ca6760f9ab.png)

```     
[  
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  ["angle", ".", [2,-2],[3,-2],0.4,90],
  ["point", "C", [2,-2]],
  ["point", "S", [3,-2]]
]
```     
