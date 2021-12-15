`[ "crosshair","", [x0, y0], [xref, yref], [fx, fy], [dpx, dpy] ]` 

Interactive crosshair for reading off co-ordinate values. The crosshair snaps to objects of type [["line"]], [["spline"]] and others (if they push components to the target list).

- `[x0,y0]` initial location in standard grid units
- `[xref, yref]` (optional, default: `[0, 0]`) origin of the co-ordinate display (infobox)
- `[fx, fy]` (optionalm, default: `[1, 1]`) x and y values of a single grid unit (scaling factors)
- `[dpx, dpy]` (optional, default: `[1, 1]`) decimal precision of the co-ordinate display