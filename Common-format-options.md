### Suppress multiplication sign and displayed fractions

`{@ (make_multsgn("blank"), a*b) @}`

<img src="https://render.githubusercontent.com/render/math?math=ab"> instead of <img src="https://render.githubusercontent.com/render/math?math=a\cdot b">

`{@ (stack_disp_fractions("i"), 1/x) @}`

<img src="https://render.githubusercontent.com/render/math?math=1/x"> instead of <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{x}">

`{@ (make_multsgn("blank"), stack_disp_fractions("i"), a*b/x) @}`

<img src="https://render.githubusercontent.com/render/math?math=ab/x"> instead of <img src="https://render.githubusercontent.com/render/math?math=\frac{a\cdot b}{x}">
