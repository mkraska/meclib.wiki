`[ "grid", "xlabel","ylabel", xmin, xmax, ymin, ymax, pix, [fx, fy], [dpx, dpy] ]`

 Grid specification (range of user co-ordinates and user unit in pixels). Must be the first object in the list, otherwise scaling of the other objects might be wrong. Scaling factors and decimal precision can be set for [[Dynamic display of coordinates]]. 

- `"xlabel"`, `"ylabel"` axis labels. If empty, no axes (arrows with tick labels) are drawn. If you want axes without labels, then specify space characters `" "` as labels.
- `xmin, xmax, ymin, ymax` co-ordinate values of the left, right, lower, upper edge of the window respectively. If max < min, then axis direction is reversed.
- `pix` distance between grid lines in pixels
- `[fx, fy]` (optional, defaults to `[1, 1]`) scaling factors for the tick values of the axes (if displayed at all) and of the dynamic coordinate display of points. 
- `[dpx, dpy]` (optional, defaults to `[1, 1]`) decimal precision of the dynamic coordinate display of points. Added in 2022 04 25.


**Hint:** If the default label placement doesn't fit your needs, then use a space as axis label (`" "`) and place the actual label using the [["label"]] object.

