MecLib is all about using STACK questions in Moodle for engineering mechanics.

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

    [[/jsxgraph]]
    ```
  - insert `meclib.js` at the indicated location
  - Specify properties of the input fields: 
     - `objects` type: string, no validation
     - `names` type: algebraic, no validation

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

    [[/jsxgraph]]
    ```
  - insert `meclib.js` at the indicated location

In both versions, the graphics is populated by providing a list of lists in the question variables.

    initdata: [
      [ "grid", "x","y", -5,5,-4,5, 50 ],
      ...
    ];
    init: stackjson_stringify(initdata);

This wiki covers
- Use of MecLib
     + [[List of Objects]]
     + [[Moving and Switching Objects]]
     + [[Diagrams with scaling and crosshair]]
     + [[Interactive Free Body Diagrams]]
     + [[Mohr's Circle]] 
- Question authoring 
    - [[Matrix input]]
    - [[Randomized texts]]
    - [[Common format options]]
    - [[Units Overview]]
    - [[Interactive Diagrams with Background Images]] (Generic JSXGraph, in german)
- Feedback generation with Maxima
    - [[Feedback Overview]]

[jsfiddle tryout](https://jsfiddle.net/swguer4p/27/)
