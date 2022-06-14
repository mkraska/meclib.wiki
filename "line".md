`[ "line", "name", [x1, x2,...], [y1, y2,...] ,dash, th ]` 

![image](https://user-images.githubusercontent.com/105876203/173602291-2c37b891-ab2a-4751-9cbf-1cea8c64e7ee.png)

try it yourself: https://jsfiddle.net/swur5gbn/12/


polyline with optional dash style ( "--", ".", "-."..defaults to solid line) and thickness (defaults to 0.8)
- `"name"` not used
- `[x1, x2,...], [y1, y2,...]` lists of x and y values. Must have same length.
- `dash` (optional, defaults to `"-"`) line style. possible values: `"-", "--", ".", "-."` (self explaining)
- `th` (optional, default: 0.8) thickness in pixel