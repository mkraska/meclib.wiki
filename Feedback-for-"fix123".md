[["fix123"]] is a built-in support with no degree of freedom. It is to be replaced by two reaction forces and a moment.

Checks done by the `fb_fix123()`:

- Is the object really of type [["fix123"]] (just for developers)?
- Is the object deactivated?
- Has meclib found any reactions by proximity check?
- Are there exactly three reactions?
- Are two reactions of type [["force"]] and one of type [["moment"]]?
- Are the two forces non-parallel?
- Do the names of the reactions match the name of the support point?


Checks done by the `fb_fix12_name()`:

- Is the base name a single character?
- Is there a direction index?
- Is the index a single character?
- Is the index one of x, y, h(orizontal), v(ertical)?
- Does the index match the actual direction?

First, the validity of the reactions is tested, then both reactions are tested for correct naming and consistency between direction index in the name and actual direction of the object.


In Arbeit...

### Typical PRT

**Feedback variables:**


```
obj: stackjson_parse(objects);
[text, isOK]: fb_fix12(obj, names, i_fix12, "Festlager B");
[ntext, nOK]: ( 
  [name1text, OK1] : fb_fix12_name(obj, names[i_fix12][1]), 
  [name2text, OK2] :  fb_fix12_name(obj, names[i_fix12][2]), 
  [sconcat(name1text, " ", name2text), OK1 and OK2])
```

**PRT node 1** test for correct direction

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.

**PRT node 2** test for correct name

Algebraic test for `nOK = true` and feedback of `{@ntext@}` in the `false` branch (with penalty of 0.5).


### `fb_fix12(o, n, i, description)`

- `o` list of objects
- `n` names field
- `i` index of [["fix12"]] object
- `description` string with Text to identify the object for the user


```
fb_fix12(o, n, i, description):=block(
    [L1, L2, R1, R2], txt: sconcat("<br>",description,": "),
     /* Is object i an fixed support? */
    if not member(o[i][1], ["fix12"]) 
    then return ([sconcat(txt, "object ", string(i), " (", o[i][1], ") is not a fixed support."), false]),
    /* Is object i de-activated */ 
    if ( last(o[i]) # "hide") then return ([sconcat(txt, " ist nicht deaktiviert."), false]),
    /* Any reactions found at i? */
    if not listp(n[i]) or n[i]=[] then return([sconcat(txt, "Keine Reaktion gefunden."), false]),
    /* Exactly 2 reaction found? */
    if (length(n[i]) > 2) then return( [sconcat(txt, "Mehr als 2 Reaktionen gefunden."), false]),
    /* Is the reaction a force? */
    if (length(n[i]) < 2) then return( [sconcat(txt, "Weniger als 2 Reaktionen gefunden."), false]),
    R1: o[n[i][1]], R2: o[n[i][2]], 
    /* Is the reaction a force? */
    if ( o[n[i][1]][1] # "force" )  
    then return ([sconcat(txt, "Die Reaktion \\(", R1[2], "\\) muss eine Kraft sein."),false]),
    if ( o[n[i][2]][1] # "force" ) 
    then return ([sconcat(txt, "Die Reaktion \\(", R2[2], "\\) muss eine Kraft sein."),false]),
    /* Equal names? */
    if (R1[2] = R2[2]) then return ([sconcat(txt, "Die Reaktionen müssen verschiedene Namen haben."),false]),
    /* Names match name of support? */
    L1: charlist(R1[2]), L2: charlist(R2[2]),
    if (first(L1) # o[i][2]) 
    then return ([sconcat(txt, "Der Name \\(", R1[2], "\\) passt nicht zum Name des Lagerpunkts."),false]),
    if (first(L2) # o[i][2]) 
    then return ([sconcat(txt, "Der Name \\(", R2[2], "\\) passt nicht zum Name des Lagerpunkts."),false]),
    /* Are the reactions non-parallel? */
    if parallelp(R1, R2) then return ([sconcat(txt, "Die Reaktionen \\(", R1[2], ",", R2[2], "\\) sind parallel."),false]),
    /* everything should be ok here */
    return([sconcat(txt, "Reaktionen \\(", R1[2], ",", R2[2], "\\) gefunden. "),true])  
);
```
### `fb_fix12_name(o, n, i)`

- `o` list of objects
- `n` names field
- `i` index of [["fix12"]] object

```
fb_fix12_name(o,i):=block([dir, name, nl, base, idx],
    name: o[i][2], nl: split(name,"_"),
    /* base name single character? */
    if slength(first(nl)) > 1 
    then return([sconcat("\\(", name, "\\): Physikalische Gr&ouml;&szlig;en immer nur mit einem Buchstabe und eventuell Index schreiben, z.B. <code>F_1</code>." ),false]),
    /* is there an index? */
    if length(nl) # 2 
    then return([sconcat("\\(", name, "\\) sollte einen Richtungsindex (x, y, h, v) haben."),false]),
    /* are name and index just a single character? */
    idx: last(nl),
    if slength(idx) > 1 
    then return([sconcat("\\(", name, "\\): Ein Buchstabe sollte für den Index reichen." ),false]),
    /* is the index known? */
    if not member(sdowncase(idx), ["h","v","x","y"]) 
    then return([sconcat("\\(", name, "\\): Der Richtungsindex sollte h, v, x oder y sein"),false]),
    /* check directions */
    dir: direction(o[i]),
    if (sdowncase(idx)="h" and abs(dir[2]) > 0.01) then
    return([sconcat("\\(", name, "\\) m&uuml;sste eine horizontale Kraft bezeichnen."),false]),   
    if (sdowncase(idx)="v" and abs(dir[1]) > 0.01) then
    return([sconcat("\\(", name, "\\) m&uuml;sste eine vertikale Kraft bezeichnen."),false]),         
    if (sdowncase(idx)="x" and (abs(dir[2]) > 0.01 or dir[1] <0) ) then
    return([sconcat("\\(", name, "\\) m&uuml;sste eine Kraft in positive x-Richtung (nach rechts) bezeichnen."),false]),         
    if (sdowncase(idx)="y" and (abs(dir[1]) > 0.01 or dir[2] <0) ) then
    return([sconcat("\\(", name, "\\) m&uuml;sste eine Kraft in positive y-Richtung (nach oben) bezeichnen."),false]),  
    /* Name is ok */
    return(["",true])
);
```
fb_fix123(o, n, i, description):=block(
    [txt, R], txt: sconcat("<br>",description,": "),
    /* Is object i a built-in support? */
    if not member(o[i][1], ["fix123"]) 
    then return ([sconcat(txt, "object ", string(i), "(",o[i][1],") is not a built-in support."), false]),
    /* Is object i de-activated */ 
    if ( last(o[i]) # "hide") then return ([sconcat(txt, " ist nicht deaktiviert."), false]),
    /* Any reactions found at i? */
    if not listp(n[i]) or n[i]=[] then return([sconcat(txt, "Keine Reaktion gefunden."), false]),
    /* Too few reactions found? */
    if (length(n[i]) <3) then return( [sconcat(txt, "Weniger als drei Reaktionen gefunden."), false]),
    /* Too many reactions found? */
    if (length(n[i]) >3) then return( [sconcat(txt, "Mehr als drei Reaktionen gefunden."), false]),
    /* 2 forces and 1 moment?*/
    lf: sublist(n[i], lambda ([x], o[x][1]="force")),
    lm: sublist(n[i], lambda ([x], o[x][1]="moment")),
    if ( length(lf) # 2 or length(lm) #1) then return ([sconcat(txt, "Kräfte: ",  length(lf), ", Momente: ", length(lm), " gefunden"),false]),
    /* Forces not parallel? */
    if (parallelp( o[lf[1]], o[lf[2]] ) ) then return([sconcat(txt, "Die Reaktionen \\(", o[lf[1]][2], "\\) und \\(", o[lf[2]][2], "\\) sind parallel."), false]),
    /* everything should be ok here */
    return([sconcat(txt, "Reaktionskräfte \\(", o[lf[1]][2], ",", o[lf[2]][2], "\\) und Moment \\(", o[lm[1]][2], "\\) gefunden."),true])
);

