`[ "node", "name", [x,y], off ]` 



try it yourself: https://jsfiddle.net/swur5gbn/32/

Node (small white circle, typically indicates hinge point) with label. 
- `"name"` label text, typeset in MathJax math mode.
- `[x,y]` center point
- `off` (optional, default: 10 pixel) offset of label text anchor from center point

![image](https://user-images.githubusercontent.com/105876203/173604939-51e5648b-c91e-4b08-9c7f-cde44013ab88.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "node", "name", [2,2] ]
]
```