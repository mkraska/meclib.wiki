[["fix13"]] is a sliding (frictionless) support with a single translational degree of freedom. It is to be replaced by a reaction force and a moment.

Checks done by `fb_fix13()`:

- Is the object really of type [["fix13"]] (just for developers)?
- Is the object deactivated?
- Has meclib found any reactions by proximity check?
- Are there exactly two reactions?
- Are one reaction of type [["force"]] and one of type [["moment"]]?
- Is the force perpendicular to the sliding direction?

Checks done by `fb_fix13_names()`:

- Do the names of the reactions match the name of the support point?
- For force reactions
  - Is the name a single character matching the support name
- For moment reactions:
  - Is the base name equal to `M`?
  - Does the index match the support name?

Example question: FBD Tutorial Parallelführung (I) at [abacus.aalto.fi/develop/4.4beta](https://abacus.aalto.fi/develop/4.4beta)

![image](https://user-images.githubusercontent.com/12987918/167019670-636f3960-8aa1-46a2-9976-998219746fa4.png)


### Typical PRT

**Feedback variables:**


```
obj: stackjson_parse(objects);
[text, isOK]: fb_fix13(obj, names, i_fix13, "Parallelführung bei B: ");
[ntext, nOK]: fb_fix13_names(obj, names, i_fix13, "");
```

**PRT node 1** test for correct direction

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.

**PRT node 2** test for correct name

Algebraic test for `nOK = true` and feedback of `{@ntext@}` in the `false` branch (with penalty of 0.5).


### [txt, isOK]: `fb_fix13(o, n, i, description)`

- `txt` feedback text
- `isOK` correctness flag
- `o` list of objects
- `n` names field
- `i` index of [["fix13"]] object
- `description` string with Text to identify the object for the user

```
fb_fix13(o, n, i, description):=block(
    [sname: o[i][2], txt: sconcat("<br>",description)],
    /* Is object a frictionless support? */
    if not member(o[i][1], ["fix13"]) 
    then return ([sconcat(txt, "object ", string(i), "(",o[i][1],") is not a frictionless support."), false]),
    /* Is object i de-activated */ 
    if ( last(o[i]) # "hide") then return ([sconcat(txt, " ist nicht deaktiviert."), false]),
    /* Any reactions found at i? */
    if not listp(n[i]) or n[i]=[] then return([sconcat(txt, "Keine Reaktion gefunden."), false]),
    /* Too few reactions found? */
    if (length(n[i]) <2) then return( [sconcat(txt, "Weniger als zwei Reaktionen gefunden."), false]),
    /* Too many reactions found? */
    if (length(n[i]) >2) then return( [sconcat(txt, "Mehr als zwei Reaktionen gefunden."), false]),
    /* 1 force and 1 moment?*/
    lf: sublist(n[i], lambda ([x], o[x][1]="force")),
    lm: sublist(n[i], lambda ([x], o[x][1]="moment")),
    if ( length(lf) # 1 or length(lm) #1) then return ([sconcat(txt, "Kräfte: ",  length(lf), ", Momente: ", length(lm), " gefunden"),false]),
    /* Forces in correct direction? */
    if (not parallelp( o[i], o[lf[1]] ) ) then return([sconcat(txt, "Die Reaktion \\(", n[lf[1]], "\\) hat nicht die richtige Richtung."), false]),
    /* everything should be ok here */
    return([sconcat(txt, "Reaktionskraft \\(", n[lf[1]], "\\) und Moment \\(", n[lm[1]], "\\) gefunden."),true])
);
```

### [txt, isOK]: `fb_fix13_names(o, n, i, description)`

- `txt` feedback text
- `isOK` correctness flag
- `o` list of objects
- `n` names field
- `i` index of [["fix13"]] object
- `description` string with Text to identify the object for the user 

Requires: [[fb_force_hvxy]], function for detailled feedback on force names.

```
fb_fix13_names(o, n, i, description):=block(
    [sname: o[i][2], txt: sconcat("",description), ir],
    /* make sure that there is at least one reaction */
    if not listp(n[i]) or n[i]=[] then return(["", false]),
    /*iterate over reactions*/
    fb_required: false,
    for ir in n[i] do (
        /* feedback for forces */
        if o[ir][1]="force" then (
             if slength(o[ir][2]) # 1 then (
                  txt: sconcat( txt, "<br> \\(", n[ir], "\\) Ein einzelner Buchstabe sollte f&uuml;r die Bezeichnung der Kraft ausreichen"),
                  fb_required: true),
            if (sname # o[ir][2]   ) then (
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