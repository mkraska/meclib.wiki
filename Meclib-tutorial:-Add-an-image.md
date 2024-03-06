Back to [[My first Meclib question]]

## Add a Meclib Image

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

<p>[[input:S_Ha]] [[validation:S_Ha]] [[feedback:Ha]]</p>
```
- Press **Save changes and continue editing**
- Press **Preview**

![image](https://github.com/mkraska/meclib/assets/12987918/b6b845df-14bf-47cd-af2d-ca8314ae35d5)

## Add the Triangle

Now we want to add a triangle. Later we will randomize it and add interactive input of the center of gravity. For now the triangle is hard-wired.

**Question variables**

- Goto the Wiki, find the [[List of Objects]] page and look for appropriate objects.  
- Candidates are [["polygon"]] and [["line"]]. We want a solid triangle, so we go to the [["polygon"]] page	
- Copy a template line to the list of objects<br>
  `[ "polygon", "name", [-1, 2], [0,3], [1,2],[0.5,1],[-0.5,1] ]`
- We just need three vertex points. The coordinates are parametrized using variables for later randomization.
- We also adjust the [["grid"]] object to reflect the actual size of the triangle and also reduce the grid size a little as not to waste screen space.

The contents of the question variables is now:
```
Ha: sqrt(a^2+b^2);

aa: 4; bb: 3;
pB: [0,0]; pC: [aa,0]; pA: [aa,bb];
initdata: [
  [ "grid", "","", -1,aa+1,-1,bb+1, 40 ],
  [ "polygon", "", pA, pB, pC ]
];
init: stackjson_stringify(initdata);
```
It is essential that the lists in `initdata` are separated by commas and that there is no comma after the last element. This frequently causes error messages when copy-pasting lines.

We use the variable names `aa` and `bb` instead of single characters because we want to keep them undefined for the algebraic input of the hypotenuse. 

- Press **Save changes and continue editing**
- Press **Preview**

![image](https://github.com/mkraska/meclib/assets/12987918/707c7081-27a3-4ac2-8603-20dac6c3f5a9)

Back to [[My first Meclib question]]
