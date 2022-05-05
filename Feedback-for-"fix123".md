[["fix123"]] is a built-in support with no degree of freedom. It is to be replaced by two reaction forces and a moment.

Checks done by `fb_fix123()`:

- Is the object really of type [["fix123"]] (just for developers)?
- Is the object deactivated?
- Has meclib found any reactions by proximity check?
- Are there exactly three reactions?
- Are two reactions of type [["force"]] and one of type [["moment"]]?
- Are the two forces non-parallel?

Checks done by `fb_fix123_names()`:

- Do the names of the reactions match the name of the support point?
- For force reactions
  - Is there a direction index?
  - Is the index a single character?
  - Is the index one of x, y, h(orizontal), v(ertical)?
  - Does the index match the actual direction?
- For moment reactions:
  - Is the base name equal to `M`?
  - Does the index match the support name?

Example question: FBD Tutorial Einspannung (I) at [abacus.aalto.fi/develop/4.4beta](https://abacus.aalto.fi/develop/4.4beta)

### Typical PRT

**Feedback variables:**


```
obj: stackjson_parse(objects);
[text, isOK]: fb_fix123(obj, names, i_fix123, "Einspannung bei B: ");
[ntext, nOK]: fb_fix123_names(obj, names, i_fix123, "");
```

**PRT node 1** test for correct direction

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.

**PRT node 2** test for correct name

Algebraic test for `nOK = true` and feedback of `{@ntext@}` in the `false` branch (with penalty of 0.5).


### [txt, isOK]: `fb_fix123(o, n, i, description)`

- `txt` feedback text
- `isOK` correctness flag
- `o` list of objects
- `n` names field
- `i` index of [["fix123"]] object
- `description` string with Text to identify the object for the user

```
fb_fix123(o, n, i, description):=block(
    [sname: o[i][2], txt: sconcat("<br>",description)],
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
    if (parallelp( o[lf[1]], o[lf[2]] ) ) then return([sconcat(txt, "Die Reaktionen \\(", n[lf[1]], "\\) und \\(", n[lf[2]], "\\) sind parallel."), false]),
    /* everything should be ok here */
    return([sconcat(txt, "Reaktionskräfte \\(", n[lf[1]], ",", n[lf[2]], "\\) und Moment \\(", n[lm[1]], "\\) gefunden."),true])
);
```

### [txt, isOK]: `fb_fix123_names(o, n, i, description)`

- `txt` feedback text
- `isOK` correctness flag
- `o` list of objects
- `n` names field
- `i` index of [["fix123"]] object
- `description` string with Text to identify the object for the user 

Requires: [[fb_force_hvxy]], function for detailled feedback on force names.

```
fb_fix123_names(o, n, i, description):=block(
    [sname: o[i][2], txt: sconcat("<br>",description), ir],
    /* make sure that there is at least one reaction */
    if not listp(n[i]) or n[i]=[] then return(["", false]),
    /*iterate over reactions*/
    fb_required: false,
    for ir in n[i] do (
        /* feedback for forces */
        if o[ir][1]="force" then (
            if (sname # first(charlist( o[ir][2] ))  ) then (
                 txt: sconcat(txt, "<br>Der Name \\(", n[ir], "\\) passt nicht zum Name des Lagerpunktes."),
                 fb_required: true),
            [ntxt,nok]: fb_force_hvxy(o, ir),
            if not nok then (
                txt: sconcat(txt, "<br>", ntxt), 
                fb_required: true)
         ),
        if o[ir][1]="moment" then (
            if (sname # last(charlist( o[ir][2] ))  ) then (
                txt: sconcat(txt, "<br>Der Name \\(", n[ir], "\\) passt nicht zum Name des Lagerpunktes."), 
                fb_required: true),
            if (first(charlist( o[ir][2] )) # "M" ) then (
                txt: sconcat(txt, "<br>Der Name \\(", n[ir], "\\) passt nicht zu einem Moment."),
                fb_required: true)
        )
    ),
    if fb_required then return([txt, false]),
    ["",true]
);


```