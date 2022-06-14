`[ "rope", "name", [x1, y1], r1, [x2,y2], r2 ]` 

![image](https://user-images.githubusercontent.com/105876203/173608799-3e4fb767-fac2-46de-8d12-f960975f03b4.png)

try it yourself: https://jsfiddle.net/swur5gbn/50/

Tangent line to two circles with center and radius given. Negative r values select the tangent point on the left side from the line C1-C2.
Represents ropes running between disks.
- `"name"` label text, typeset as normal text. Add `\\(` and `\\)` to enforce math mode.
- `[x1, y1]` center of first disk
- `r1` radius of first disk (can be zero, then line starts at the center)
- `[x2, y2]` center of second disk
- `r2` radius of second disk (can be zero, then line ends at the center)

![image](https://user-images.githubusercontent.com/12987918/167027194-ecdb0105-64b9-4742-b55d-0dbd53a1dc86.png)
