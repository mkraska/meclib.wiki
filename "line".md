`[ "line", "name", [x1, x2,...], [y1, y2,...] ,dash, th ]` 



polyline with optional dash style ( "--", ".", "-."..defaults to solid line) and thickness (defaults to 0.8)
- `"name"` not used
- `[x1, x2,...], [y1, y2,...]` lists of x and y values. Must have same length.
- `dash` (optional, defaults to `"-"`) line style. possible values: `"-", "--", ".", "-."` (self explaining)
- `th` (optional, default: 0.8) thickness in pixel

### Example

![image](https://user-images.githubusercontent.com/105876203/176012291-9a4b5e8c-8b4f-4c67-b03e-e2f9bea05eb9.png)


```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "line", "name", [1, 2,3,4], [1,2,2,1] ],
  [ "line", "name", [2,3], [1,1],"--" ]
]
```