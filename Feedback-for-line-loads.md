[["q"]] is line load with constant or linearly varying (trapezoidal) distribution. It is replaced by one or two resultant forces. Two forces may be convenient, if a trapezoidal distribution is mentally split into a constant and a triangualar part.

Checks done by `fb_q()`:

- Is the object really of type [["q"]] (just for developers)?
- Is the object deactivated?
- Is there at least one resultant?
- Make sure that no moments are among the identified resultants
- if there is a single resultant:
  - Correct direction?
  - Correct value?
  - Correct position? Must go through the centroid of the line load
- If there are more than one resultants:
  - Are there exactly 2 resultants?
  - Are two resultants sensible? (trapezoidal line load)
  - Are the directions correct?
  - Are the values in terms of the correct variables?
  - Is the sum of the resultants correct?
  - Does the common centroid of the resultants match the centroid of the line load?

This function is used for [[Feedback for Free Body Diagrams]]


Example question: "FBD Tutorial Streckenlastresultierende (I)" at [abacus.aalto.fi/develop/4.4beta](https://abacus.aalto.fi/develop/4.4beta)

![image](https://user-images.githubusercontent.com/12987918/167292063-b935d10e-54b7-4b1f-b0bc-56354611f188.png)

### Typical PRT

**Feedback variables:**


```
obj: stackjson_parse(objects);
[text, isOK]: fb_q(obj, names, i_q, "Streckenlast: ", q_0, q_0, a);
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

**Note: Function requires [[fb_vars]]**

```
fb_q(o, n, i, description,q1,q2,le):=block(
    [varcheck, txt: sconcat("<br>",description), v: o[i][5]-o[i][4], ir, ir1, ir2],
    /* Resultant force */
    mag: (cabs(v[1]+%i*v[2]))*le*(q1+q2)/2, a0: carg(v[1]+%i*v[2]),
    xref: (o[i][4]*(2/3*q1+q2/3)+o[i][5]*(q1/3+2/3*q2))/(q1+q2), 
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
        for ir in lm do txt: sconcat(txt, "\\(", ssubst ("\\,","*" , string(n[ir])), "\\) "),
        return ([sconcat(txt, "ist keine Kraft." ),false])
    ),

    if (length(n[i]) =1) then (     /* just one reaction */
      /* correct direction? */
      ir: n[i][1],
      if abs(angle(Rref, o[ir]))>0.01 then 
        return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir])), " \\) hat nicht die richtige Richtung.") ,false]),
      /* correct value */
      varcheck: fb_vars(n[ir], mag, []),
      if varcheck # "" then return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir])), " \\) hat nicht den richtigen Betrag. ", varcheck) ,false]),
      if (mag-n[ir])/mag>0.01 then 
         return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir])), " \\) hat nicht den richtigen Betrag. ") ,false]),
      /* correct position? */
      if abs(moment_of_force(xref, o[ir], 1, 1) ) > 0.01 then  
        return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir])), " \\) geht nicht durch den Schwerpunkt. ") ,false])
    ) else ( /* two resultants, should be a trapezoidal load */
      /* just two resultants? */
      if (length(n[i]) >2) then (
        txt: sconcat(txt, "Mehr als zwei Resultierende gefunden: "),
        for ir in n[i] do txt: sconcat(txt, "<br>\\(", ssubst ("\\,","*" , string(n[ir])), "\\) "),
        return([sconcat(txt, "<br>Höchstens zwei Resultierende sind sinnvoll.") ,false])
      ),
      if q1 = q2 then return([sconcat(txt, "<br>Bei konstanter Streckenlast sollte eine Resultierende ausreichen.") ,false]),
      if q1*q2 =0 then return([sconcat(txt, "<br>Bei einer Dreiecks-Streckenlast sollte eine Resultierende ausreichen.") ,false]),
      /* correct direction? */
      ir1: n[i][1], ir2: n[i][2],
      if abs(angle(Rref, o[ir1]))>0.01 then 
        return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir1])), " \\) hat nicht die richtige Richtung.") ,false]),
      if abs(angle(Rref, o[ir2]))>0.01 then 
        return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir2])), " \\) hat nicht die richtige Richtung.") ,false]),
      /* correct value */
      varcheck: fb_vars(n[ir1], mag, []),
      if varcheck # "" then return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir1])), " \\) kann nicht stimmen. ", varcheck) ,false]),
      varcheck: fb_vars(n[ir2], mag, []),
      if varcheck # "" then return([sconcat(txt, "<br>Die Resultierende \\(", ssubst ("\\,","*" , string(n[ir2])), " \\) kann nicht stimmen. ", varcheck) ,false]),
      if (mag-n[ir1]-n[ir2])/mag>0.01 then 
         return([sconcat(txt, "<br>Die Summe der Resultierenden \\(", ssubst ("\\,","*" , string(n[ir1]+n[ir2])), " \\) hat nicht den richtigen Wert. ") ,false]),
      /* correct position? */
     if abs(moment_of_force(xref, o[ir1], n[ir1], 1) + moment_of_force(xref, o[ir2], n[ir2], 1) ) > 0.01 then  
        return([sconcat(txt, "<br>Pr&uuml;fen Sie die Lage der Resultierenden.  <br>\\(", ssubst ("\\,","*" , string(n[ir1])), " \\) <br>\\(", ssubst ("\\,","*" , string(n[ir2])), " \\) <br>Der gemeinsame Schwerpunkt passt nicht zu dem der Streckenlast. ") ,false])

    ),
   [sconcat(txt, "Resultierende OK") ,true]
);
```

