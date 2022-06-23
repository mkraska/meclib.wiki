`[ "dashpot", "name", [x1,y1], [x2,y2], r, offset ]` 


dashpot (for oscillators)
- `"name"` label, typeset in MathJax math mode
- `[x1,y1], [x2,y2]` start and end point
- `r` (optional, default: equivalent to 6 pixels) radius of the symbol in grid units
- `offset` (optional, default: equivalent to r plus 8 pixels) lateral offset of the label


![image](https://user-images.githubusercontent.com/105876203/173238780-3c4b4566-aba6-4a91-aa4d-d61eff32d8dc.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [1,1], [0,0] ],
  [ "dashpot", "name", [1,1], [3,1]]
]
```