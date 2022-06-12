`[ "dim", "name", [x1, y1], [x2,y2], off ]` 

![Dim_off-1](https://user-images.githubusercontent.com/105876203/173238862-a83b9d18-d283-4af7-b117-150ff85cfae4.JPG)

try it yourself: https://jsfiddle.net/y37enaqm/16/

Linear dimension with label
- `"name"` label text, typeset in MathJax math mode (stars `*` are replaced by small spaces `\;`)
- `[x1, y1], [x2,y2]` reference points
- `off` offset of the actual annotation from the baseline defined by the reference points. Offset counts positive to the left side seen from point 1 to point 2. If zero, short end lines are drawn.