`[ "fix12", "name", [x, y], angle, state ]`

fixed bearing with label, horizontal base line for angle = 0

- `"name"` label, typeset in MathJax math mode.
- `[x, y]` pivot point
- `angle `angle counter-clockwise from horizontal direction, in °
- `state` (optional, default: `"locked"`) `"hide"` or `"show"`. If missing, object can't be switched interactively.

### Feedback Functions

`fix12(o, n, i, description)`

- `o` list of objects 
- `n` names field
- `i` index of the support in the list of objects
- `description` string at the beginning of the feedback text. Use it to describe what entity you are giving feedback for, e.g. `Support A`

Use the function [[forceNameCheck]] for further feedback on force naming.

```
fix12(o, n, i, description):=block(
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

