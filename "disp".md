`[ "disp", "name", [x,y], angle, offset, length]` 

![image](https://user-images.githubusercontent.com/105876203/173241523-f36213c7-4cfe-4b2a-a0b6-e293b0799ccf.png)

try it yourself: https://jsfiddle.net/y37enaqm/24/

small red arrow with label (indication of displacement). Same as [[dir]], except for the color.
- `"name"` label, typeset in MathJax math mode
- `[x,y]` start point
- `angle` arrow direction, counter-clockwise from x-axis, in °. 
- `offset` (optional, defaults to 10 pixels) distance from arrow to text anchor point in pixels. If `offset` < 0, then the label is placed at the tail of the arrow, otherwise at the head.
- `length` (optional, defaults to equivalent of 24 pixels), in standard grid units 
