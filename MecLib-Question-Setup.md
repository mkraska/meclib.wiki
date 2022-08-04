MecLib is all about using STACK questions in Moodle for engineering mechanics.

###Question variables

Include feedback functions as required

```
stack_include("https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_value.mac");
stack_include("https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_fbd.mac");
```

- **Interactive mode**: modifications by the user are stored in the STACK input field `objects` and data for support of assessment is stored in input field `names`
  - add the following lines to the question text:
    ```
    <p hidden>[[input:objects]] [[validation:objects]]</p>
    <p hidden>[[input:names]] [[validation:names]] </p>
    [[jsxgraph width='500px' height='400px' input-ref-objects="stateRef" input-ref-names="fbd_names" ]]
    var mode  = "STACK";
    const initstring = {#init#};
    const centeredLabelStyle = {size:0, showInfobox:false, label:{offset:[-6,0], 
      anchorX:'left', anchorY:'middle'}};
    // End of STACK header

    // insert meclib.js here
    [[include src="https://raw.githubusercontent.com/mkraska/meclib/main/meclib.js" /]]

    [[/jsxgraph]]
    ```
  - insert [meclib.js](https://raw.githubusercontent.com/mkraska/meclib/main/meclib.js) at the indicated location
  - Specify properties of the input fields: 
     - `objects` type: string, no validation
     - `names` type: algebraic, no validation, allow float

- **Non-interactive mode**: Modifications, if possible, aren't stored
  - add the following lines to the question text:
    ```
    [[jsxgraph width='250px' height='250px' ]] 
    var mode  = "STACK";
    var stateRef;
    const initstring = {#init#};
    const centeredLabelStyle = {size:0, showInfobox:false, label:{offset:[-6,0], 
      anchorX:'left', anchorY:'middle'}};
    // End of STACK header

    // insert meclib.js here
    [[include src="https://raw.githubusercontent.com/mkraska/meclib/main/meclib.js" /]]

    [[/jsxgraph]]
    ```
  - insert [meclib.js](https://raw.githubusercontent.com/mkraska/meclib/main/meclib.js) at the indicated location


In both versions, the graphics is populated by providing a list of lists in the question variables.

    initdata: [
      [ "grid", "x","y", -5,5,-4,5, 50 ],
      ...
    ];
    init: stackjson_stringify(initdata);

### Inclusion by Link

In STACK 4.4, you can insert meclib using the inclusion block instead of bulk pasting from clipboard:


    [[include src="https://raw.githubusercontent.com/mkraska/meclib/main/meclib.js" /]]


This link points to the newest version of meclib. However, for changes to take effect, the question with the inclusion block has to be edited and saved. Any dummy edit will do.

### Multiple Images

A question can have more than one Meclib image. Currently, inclusion of meclib is required in each individual [[jsxgraph]] region. 

You have to define individual variables for the contents, similar to `init` in the question variables or in the feedback variables.

Example: TM3 02 03 (general feedback with separate image)
