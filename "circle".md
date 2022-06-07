`[ "circle", "name", [xc, yc], [xp,yp] , angle]` 

![image](https://user-images.githubusercontent.com/105876203/172455760-db2717d0-f447-4c86-b932-6fe9f71f46d0.png)

`[ "circle", "name", [xc, yc], radius , angle] `

Circle with centerpoint, point on perimeter or radius, angle for dimension. The annotation for the radius is only drawn if name is not empty. If the angle is negative, the dimension is inside the circle, otherwise it is outside.
- `"name"` label text for the radial dimension
- `[xc, yc]` center point
- `[xp,yp]` point on perimeter (alternative to specification of radius)
- `radius` radius
- `angle` angular position of the radial dimension glyph (arrow with label). If negative, the arrow is inside the circle, otherwise it is outside.