`[ "angle", "name", [xc, yc], [xs,ys], radius, angle ] `

angular dimension consisting of two radial lines, arc and label. 

`[ "angle", ".", [xc, yc], [xs,ys], radius, (-)90 ] `

![Angle](https://user-images.githubusercontent.com/105876203/172452317-3cddc994-fe4c-4eb0-8a98-f5fffe32b565.JPG)

symbol for right angle (dot inside arc)

try it yourself: https://jsfiddle.net/ks5yaqzn/5/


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
