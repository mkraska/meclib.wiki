`[ "label", "name", [x, y], color ]` 


label, text anchor is center left, typeset in text mode. To use MathJax math mode bracket the label with `\\( \\)`.
- `"name"` label text
- `[x, y]` position of text anchor
- `color` (optional, default: `"black"`) label color

### Example

![image](https://user-images.githubusercontent.com/105876203/173601499-2513b1d4-75bd-481d-9331-ee9d0b64046b.png)

```
[
  [ "grid", "x","y", -5,5,-4,5, 50, [10,10], [0,0] ],
  [ "label", "name", [2, 2] ]
]
```