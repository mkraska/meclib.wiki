`[ "crosshair","", [x0, y0], [xref, yref], [fx, fy], [dpx, dpy] ]` 




Interactive crosshair for indicating or reading off co-ordinate values. The crosshair snaps to objects of type [["line"]], [["spline"]] and others (if they push components to the target list).

- `[x0,y0]` initial location in standard grid units
- `[xref, yref]` (optional, default: `[0, 0]`) origin of the co-ordinate display (infobox)
- `[fx, fy]` (optionalm, default: `[1, 1]`) x and y values of a single grid unit (scaling factors)
- `[dpx, dpy]` (optional, default: `[1, 1]`) decimal precision of the co-ordinate display

Usage examples:
- picking coordinate values from function graphs
- indicating locations of centroids
- indication of reference points for moments

![image](https://user-images.githubusercontent.com/105876203/173238611-4350e2a5-a44d-4311-ac54-47d9e2fac8c1.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [1,1], [0,0] ],
  [ "crosshair","", [1.5, 1] ]
]
```
