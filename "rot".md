`[ "rot", "name", [x1, y1], [x2,y2], [x3,y3] ]` 

![image](https://user-images.githubusercontent.com/105876203/173609555-51723528-adb4-421a-b707-e9e331dce4cc.png)

try it yourself: https://jsfiddle.net/swur5gbn/56/

Red thin arc with arrow (to indicate rotational kinematic quantities) specified by center point, tail point (defines start angle and radius) and label point (defines end angle and radial label position. Orientation is such that the angle is less then 180° (shortest arc from start angle to end angle).

If the label placement is not good, suppress it using "" as name and use a [["label"]] object with "red" color.
- `"name"` label text, typeset in MathJax math mode
- `[x1, y1], [x2,y2], [x3,y3]` center point, radius point, label point, respectively.
