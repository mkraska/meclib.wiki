[["fix1"]] is a unidirectional support. It is to be replaced by a single reaction force.

Checks done by the `fb_fix1()`:

- Is the object really of type [["fix1"]] (just for developers)?
- Is the object deactivated?
- Has meclib found any reactions by proximity check?
- Is there exactly one reaction?
- Is the reaction of type [["force"]] as opposed to [["moment"]]?
- Is the reaction normal to the direction of unconstrained motion?

Checks done by the `fb_fix1_name()`:

- Is the name a single character?
- Does the name of the reaction match the name of the support point?




### Typical PRT

**Feedback variables:**

```
obj: stackjson_parse(objects);
[text, isOK]: fb_fix1(obj, names, i_fix1, "Loslager A");
[ntext, nOK]: fb_fix1_name(obj, names, i_fix1);
```

**PRT node 1** test for correct direction

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.

**PRT node 2** test for correct name

Algebraic test for `nOK = true` and feedback of `{@ntext@}` in the `false` branch (with penalty of 0.5).


### `fb_fix1(o, n, i, description)`

- `o` list of objects
- `n` names field
- `i` index of `fix1` object
- `description` string with Text to identify the object for the user


```
fb_fix1(o, n, i, description):=block(
    [txt, R], txt: sconcat("<br>",description,": "),
    /* Is object i a fixed support */
    if ( o[i][1] # "fix1" ) then return ([sconcat(txt, "object ", string(i), " is not a fixed support (fix1)"), false]),
    /* Is object i de-activated */ 
    if ( o[i][length(o[i])] # "hide") then return ([sconcat(txt, " ist nicht deaktiviert."), false]),
    /* Any reactions found at i? */
    if not listp(n[i]) or n[i]=[] then return([sconcat(txt, "Keine Reaktion gefunden."), false]),
    /* Exactly 1 reaction found? */
    if (length(names[i]) > 1) then return( [sconcat(txt, "Mehr als eine Reaktion gefunden."), false]),
    /* Is the reaction a force? */
    if ( o[names[i][1]][1] # "force" ) then return ([sconcat(txt, "Die Reaktion muss eine Kraft sein."),false]),
    /* Now ready for examination of the reaction */
    R: o[names[i][1]], 
    /* Is the force normal to the support? */
    if not parallelp(R, o[i]) then return ([sconcat(txt, "Die Reaktion \\(", R[2], "\\) hat nicht die richtige Richtung."),false]),
    /* everything should be ok here */
    return([sconcat(txt, "Reaktion \\(", R[2], "\\) gefunden."),true])   
);
```
### `fb_fix1_name(o, n, i)`

- `o` list of objects
- `n` names field
- `i` index of `fix1` object

```
fb_fix1_name(o, n, i):=block(
    [R], 
    if not listp(names[i]) then return(["",false]),
    R: o[names[i][1]], 
    /* name checking */
    if slength(R[2]) # 1 then return(["Ein einzelner Buchstabe sollte f&uuml;r die Bezeichnung der Kraft ausreichen.",false]),
    if R[2] # o[i][2] then return(["Der Name der Reaktionskraft sollte zum Namen des Lagerpunkts passen.", false]),
    /* everything should be ok here */
    return(["",true])   
);
);
```