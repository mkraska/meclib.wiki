`[ "angle", "name", [xc, yc], [xs,ys], radius, angle ] `

angular dimension consisting of two radial lines, arc and label. 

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

`[ "angle1", "name", [xc, yc], [xs,ys], radius, angle ] `

![Angle1](https://user-images.githubusercontent.com/105876203/172453236-6c9108e3-9038-4999-afe7-4d574c5ffe02.JPG)

version with single arrow

try it yourself: https://jsfiddle.net/ks5yaqzn/10/

`[ "angle2", "name", [xc, yc], [xs,ys], radius, angle ]` 

![Angle2](https://user-images.githubusercontent.com/105876203/172453391-2c4f314a-ef74-4562-8ffa-27a94b76a3a7.JPG)

version with two arrows

try it yourself: https://jsfiddle.net/ks5yaqzn/12/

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
