## Example of a diagram with interactive crosshair and scaled axes.

If the optional `[fx,fy}` argument of "grid" is used, then the tick values at the axes are scaled accordingly. These axes are drawn if their labels are non-empty. Here we use just a space character because the default label positioning is inappropriate. 

The scaling can be conveyed to the crosshair object, where we also can set the decimal places of the co-ordinate infobox (appears when mouse is on crosshair)

The spline objects are defined in terms of unscaled grid units. The style "pure" hides all items except the curve. Also highlighting is switched off in order to not expose the bounds of the individual splines to the user.

![](https://github.com/mkraska/meclib/blob/1d175b182567e6ae3e67c8f88ba4773b15b0bff0/iMecLib/diagram-demo.png)

    initdata: [ 
      [ "grid", " ", " ", -0.5,maxx, -1, maxy, 40, [fx, fy] ],
      [ "label", "\\(\\sigma \\) in MPa", [0.6,maxy-0.5] ],
      [ "label", "\\(\\varepsilon \\) in %", [maxx-0.9,0] ],  
      [ "spline", "eqn", p0, p0, p1, p0, p1, "", "pure"],
      [ "spline", "eqn", p0, p1, p2, p0, p2+[1,0], "", "pure"],
      [ "spline", "eqn", p0, p2, p3, p2+[1,0], p4, "", "pure"],
      [ "crosshair", "", [2,2], [0,0], [fx,fy], [2,1] ]
    ];
    init: stackjson_stringify(float(initdata));

[diagram-demo.xml](https://github.com/mkraska/meclib/blob/main/iMecLib/diagram-demo.xml)