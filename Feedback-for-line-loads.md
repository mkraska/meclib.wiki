[["q"]] is line load with constant or linearly varying (trapezoidal) distribution. It is replaced by one or two resultant forces. Two forces may be convenient, if a trapezoidal distribution is mentally split into a constant and a triangualar part.

Checks done by `fb_q()`:

- Is the object really of type [["q"]] (just for developers)?
- Is the object deactivated?
- Is there at least one resultant?
- Make sure that no moments are among the identified resultants
- if the line load is constant (`q1` = `q2`):
  - Is there exactly one resultant?
  - Correct direction?
  - Correct value?
  - Correct position? Must go through the centroid of the line load

This function is used for [[Feedback for Free Body Diagrams]]


Example question: "FBD Tutorial Streckenlastresultierende (I)" at [abacus.aalto.fi/develop/4.4beta](https://abacus.aalto.fi/develop/4.4beta)

![image](https://user-images.githubusercontent.com/12987918/167268820-b0bde972-3b85-4f73-8e74-3156a6c3aa3a.png)

### Typical PRT

**Feedback variables:**


```
obj: stackjson_parse(objects);
[text, isOK]: fb_q(obj, names, i_q, "Streckenlast: ", q_0, q_0, a);```
```

**PRT node 1** 

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.


### [txt, isOK]: `fb_q(o, n, i, description, q1, q2, le)`

- `txt` feedback text
- `isOK` correctness flag
- `o` list of objects
- `n` names field
- `i` index of [["fix13"]] object
- `description` string with Text to identify the object for the user
- `q1` value at startpoint
- `q2` value at endpoint
- `le` grid unit length

```
fb_q(o, n, i, description,q1,q2,le):=block(
    [varcheck, txt: sconcat("<br>",description), v: o[i][5]-o[i][4], ir],
    /* Resultant force */
    mag: (cabs(v[1]+%i*v[2]))*le*(q1+q2)/2, a0: carg(v[1]+%i*v[2]),
    xref: (o[i][4]*q1+o[i][5]*q2)/(q1+q2), 
    Rref: [ "force", mag, xref, xref+[-sin(a0+o[i][8]*pi/180), -cos(a0+o[i][8]*pi/180)] ],
    /* Is object a line load? */
    if not member(o[i][1], ["q"]) 
       then return ([sconcat(txt, "object ", string(i), "(",o[i][1],") is not a line load."), false]),
    /* Is object i de-activated */ 
    if ( last(o[i]) # "hide") then return ([sconcat(txt, " ist nicht deaktiviert."), false]),
    /* Any reactions found at i? */
    if not listp(n[i]) or n[i]=[] then return([sconcat(txt, "Keine Resultierende gefunden."), false]),
    /* forces only?*/
    lm: sublist(n[i], lambda ([x], o[x][1]="moment")),
    if ( length(lm) # 0 ) then (
        for ir in lm do txt: sconcat(txt, "\\(", n[ir], "\\) "),
        return ([sconcat(txt, "ist keine Kraft." ),false])
    ),
    if q1 = q2 then (        /* constant */
      /* just one resultant? */
      if (length(n[i]) >1) then (
        txt: sconcat(txt, "Mehr als eine Resultierende gefunden: "),
        for ir in n[i] do txt: sconcat(txt, "\\(", n[ir], "\\) "),
        return([sconcat(txt, "<br>Genau eine Kraft muss ihren Anfangs- oder Endpunkt auf der ersetzten Streckenlast haben.") ,false])
      ),
      /* correct direction? */
      ir: n[i][1],
      if abs(angle(Rref, o[ir]))>0.01 then 
        return([sconcat(txt, "<br>Die Resultierende \\(", n[ir], " \\) hat nicht die richtige Richtung.") ,false]),
      /* correct value */
      varcheck: fb_vars(n[ir], mag, []),
      if varcheck # "" then return([sconcat(txt, "<br>Die Resultierende \\(", n[ir], " \\) hat nicht den richtigen Betrag. ", varcheck) ,false]),
      if (mag-n[ir])/mag>0.01 then 
         return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir])), " \\) hat nicht den richtigen Betrag. ") ,false]),
      /* correct position? */
      if abs(moment_of_force(xref, o[ir], 1, 1) ) > 0.01 then  
        return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir])), " \\) geht nicht durch den Schwerpunkt. ") ,false])
    ) else ( /* trapezoidal */
         if (length(n[i]) >2) then (
             txt: sconcat(txt, "Mehr als zwei Resultierende gefunden: "),
             for ir in n[i] do txt: sconcat(txt, "\\(", n[ir], "\\), eine oder zwei Kräfte müssen ihren Anfangs- oder Endpunkt auf der ersetzten Streckenlast haben."),
             return([txt,false])
        )
    ),
   [sconcat(txt, "Resultierende OK") ,true]
);
```

