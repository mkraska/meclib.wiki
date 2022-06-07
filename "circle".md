`[ "circle", "name", [xc, yc], [xp,yp] , angle]` 

![image](https://user-images.githubusercontent.com/105876203/172455913-80069542-5051-41c9-97d3-3f90119b7101.png)

try it yourself: https://jsfiddle.net/ks5yaqzn/32/


`[ "circle", "name", [xc, yc], radius , angle] `

try it yourself: https://jsfiddle.net/ks5yaqzn/30/

Circle with centerpoint, point on perimeter or radius, angle for dimension. The annotation for the radius is only drawn if name is not empty. If the angle is negative, the dimension is inside the circle, otherwise it is outside.
- `"name"` label text for the radial dimension
- `[xc, yc]` center point
- `[xp,yp]` point on perimeter (alternative to specification of radius)
- `radius` radius
- `angle` angular position of the radial dimension glyph (arrow with label). If negative, the arrow is inside the circle, otherwise it is outside.