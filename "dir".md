`[ "dir", "name", [x,y], angle, offset, length]`

![image](https://user-images.githubusercontent.com/105876203/173241108-018987e1-14a5-4b6d-94f1-613433851958.png)

try it yourself: https://jsfiddle.net/y37enaqm/20/


small arrow with label (indication of coordinate axes). 
- `"name"` label, typeset in MathJax math mode
- `[x,y]` start point
- `angle` arrow direction, counter-clockwise from x-axis, in °. 
- `offset` (optional, defaults to 10 pixels) distance from arrow to text anchor point in pixels. If `offset` < 0, then the label is placed at the tail of the arrow, otherwise at the head.
- `length` (optional, defaults to equivalent of 24 pixels), in standard grid units 
