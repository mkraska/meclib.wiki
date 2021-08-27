Interactive free body diagrams require a force and moment generator and eventually objects which can be activated and de-activated.

In the image below you see a force generator, a moment generator, static (pre-defined, immutable) force and moment objects, as well as an interactively generated force and moment each. 

The generators consist of a name input box- It is pre-filled with a unique, unused name, which can be overwritten.
New objects are created by simply dragging the gray arrow to some location on the canvas. 
Objects are deleted by dragging at least one control point outside the canvas (drag the blue arrow).

[jsfiddle](https://jsfiddle.net/vtmeq12x/18/)

![](https://github.com/mkraska/meclib/blob/7691a1b7592eefdd32bfe214e39dfe71495b9466/iMecLib/forceGen.png)

```
[
  [ "grid", "", "", 0,8, 0, 8, 40 ],
  [ "force", "F", [1,4], [1,5] ],
  [ "force", "F", [1,3], [2,3], -5 ],
  [ "moment","M_0",[3.1,2],[2.7,2.6],[3.5,2.6] ],
  [ "forceGen", "F_1", [0.5,7.5] ],
  [ "momentGen", "M_1", [2.5,7.5] ]
]
```