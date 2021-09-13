### Generic Validation Feedback

This feedback is to incicate the recognized replacement relations in free body diagrams. All de-activated objects are checked for forces or moments close to them. 

In order to identify the replaced items for the user, a list of textual descriptions has to be provided.

### Question variables

Here we define the description list by copying the initdata and replacing the required entries( objects with "hide" or "show" state)
```
/* iMecLib objects */
pA: [0,0]; pB: [3,0]; pC: [5, -1]; 

initdata: [ 
  [ "grid", "", "", -1.5, 6.5, -2.5, 4, 40],
  [ "forceGen", "F_1", [-0.5,3.5]],
  [ "momentGen", "M_1", [1.5,3.5]],  
  [ "beam", "", pA, pB, 0.15],
  [ "bar", "", pB, pC, "show" ],
  [ "fix12", "A", pA, 0, "show" ],
  [ "fix12", "C", pC, 0, "show" ],
  [ "label", "\\(B\\)", pB+[-0.2,-0.5] ],
  [ "q", "", "q_0", pA+[0,0.3], pB+[0,0.3], 0.7,0.7,0, "show"]
];
init: stackjson_stringify(float(initdata));

description: initdata;
description[9]: "Streckenlast zwischen A und B";
```

### Activation/Deactivation 

`is(names[n]="show"` is true if element with index n is activated and false if not.

This can be used to check if all supports or distributed loads are de-activated.

### Attached Forces and Moments

if a de-activated element has active forces or moments nearby, a list of indices is returned in the `names` list

