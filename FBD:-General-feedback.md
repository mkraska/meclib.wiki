### Question Variables

```
/* Für die Musterlösung: */
refdata: [
  ["grid","","",-2,5,-4,3,40],
  ["bar","1",[0,0],pC,"HIDE"],
  ["beam","white","gray80",[0,0],[3,0],0.15],
  ["crosshair","", [0, 0], [0,0], [1,1], [1,1], "grid" ],
  ["dim","a",[3,2],[4,2],0],
  ["fix12","C",pC,0],
  ["fix13","B",[3,0],180,"HIDE"],
  ["node","A",[0,0]],
  [ "q", qn1,qn2, [0, 0.2], [3,0.2], q1 , q2, 0,"HIDE"]
  ["force","F_1",[0,0],0.6*pC,10],
  ["moment","M_B",[3,0],[2.7,-0.5],[3.5000000000000018,-0.5]],
  ["force","B",[3,0],[4,0],10,],
  ["force", Rq,[xcg,1.6],[xcg,0.5],10]
];
ref: stackjson_stringify(refdata);
```