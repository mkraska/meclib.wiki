`[ "frame", "name", [[x1,y1], [x2, y2], ...], roudness ]` 

* object to create a setting that accentuates the inlying objects
 


### Example

<img width="288" alt="Bildschirmfoto 2023-06-27 um 16 24 56" src="https://github.com/mkraska/meclib/assets/105876203/48511a38-2b5b-4718-b8e3-3cf0d6afef67">


```
[ 
  [ "grid", "", "", -2, 8, -3.5, 4, 30],
  [ "beam", "", [-1, 1.2], [7, 1.2], 0.2],
  [ "fix12", "A", pA, 0, "show" ],
  [ "fix12", "B", pB, 0, "show" ],
  [ "bar", "1", pA, pD, show ],
  [ "bar", "2", pA, pG, show ],
  [ "bar", "3", pB, pH, show ],
  [ "force", "F", pF, pF-[0,1.5] ],
  [ "forceGen", "F_1", [1,3]],
  [ "momentGen", "M_1", [3.5,3.0]],
  [ "frame", [[-1.5,1.75], [7.5,1.75], [7.5,-1.5], [-1.5, -1.5]] ]
]
```