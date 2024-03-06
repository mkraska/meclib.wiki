### Add a Meclib Image

**Question variables**

- Find the template for Meclib objects on Wiki page [[Home]]> [[MecLib Question Setup]]
- Copy it to the question variables (after the model answer)
- Remove the dummy line `...` and the comma at the end of the preceeding line.
  ```
  initdata: [
    [ "grid", "x","y", -5,5,-4,5, 50 ]
  ];
  init: stackjson_stringify(initdata);
  ```
This is the minimal list of Meclib objects, we are going to add objects soon. First we complete the settings.
The [["grid"]] object is always required. It defines the axes labels, the axes ranges and the size of a grid unit in points.

**Question text**

- Find the Question text block for **Non-interactive** Meclib images on Wiki page [[Home]]> [[MecLib Question Setup]]
- Copy it to the question text (between description and input fields) This block is entirely problem-independent and won't be modified however complex your question will become.

The question text should look like this:
```
<p>Give the general formula for the length of the hypotenuse \(c\) 
   of a right-angled triangle with sides \(a\) and \(b\).</p>

<div style="float:right">
[[jsxgraph width='250px' height='250px' ]] 
var mode  = "STACK";
var stateRef;
const initstring = {#init#};
const centeredLabelStyle = {size:0, showInfobox:false, label:{offset:[-6,0], 
  anchorX:'left', anchorY:'middle'}};
// End of STACK header
[[include src="https://raw.githubusercontent.com/mkraska/meclib/main/imeclib.js" /]]
[[/jsxgraph]]</div>

<p>[[input:S_Ha]] [[validation:S_Ha]] [[feedback:Ha]]</p>```
- Press **Save changes and continue editing**
- Press **Preview**
```

![image](https://github.com/mkraska/meclib/assets/12987918/b6b845df-14bf-47cd-af2d-ca8314ae35d5)


