`[ "grid", "xlabel","ylabel", xmin, xmax, ymin, ymax, pix, [fx, fy] ]`

 Grid specification (range of user co-ordinates and user unit in pixels). Must be the first object in the list, otherwise scaling of the other objects might be wrong. 

- `"xlabel"`, `"ylabel"` axis labels. If empty, no axes (arrows with tick labels) are drawn. If you want axes without labels, then specify space characters `" "` as labels.
- `xmin, xmax, ymin, ymax` co-ordinate values of the left, right, lower, upper edge of the window respectively. If max < min, then axis direction is reversed.
- `pix` distance between grid lines in pixels
- `[fx, fy]` (optional, defaults to `[1, 1]`) scaling factors for the tick values of the axes. Only relevant if axes are actually displayed (non-empty labels) 

**Hint:** If the default label placement doesn't fit your needs, then use a space as axis label (`" "`) and place the actual label using the [["label"]] object.