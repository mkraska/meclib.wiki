`[ "circle", "name", [xc, yc], [xp,yp] , angle]` 


`[ "circle", "name", [xc, yc], radius , angle] `


Circle with centerpoint, point on perimeter or radius, angle for dimension. The annotation for the radius is only drawn if name is not empty. If the angle is negative, the dimension is inside the circle, otherwise it is outside.
- `"name"` label text for the radial dimension
- `[xc, yc]` center point
- `[xp,yp]` point on perimeter (alternative to specification of radius)
- `radius` radius
- `angle` angular position of the radial dimension glyph (arrow with label). If negative, the arrow is inside the circle, otherwise it is outside.

![image](https://user-images.githubusercontent.com/105876203/176696900-bb5f3771-a2a2-4f53-b153-04e2e6144789.png)

```
[
    [ "grid", "","", -5,6,-5,5, 50 ],
    [ "circle", "r", [-2, 2], [-1,2] , 45],
    [ "circle", "r", [2, 2], 1 , -45],
    [ "point", "C", [2,2]],
    [ "point", "C", [-2,2]]
]
```

