[["fix123"]] is a built-in support with no degree of freedom. It is to be replaced by two reaction forces and a moment.

Checks done by `fb_fix123()`:

- Is the object really of type [["fix123"]] (just for developers)?
- Is the object deactivated?
- Has meclib found any reactions by proximity check?
- Are there exactly three reactions?
- Are two reactions of type [["force"]] and one of type [["moment"]]?
- Are the two forces non-parallel?
- Do the names of the reactions match the name of the support point?


To be checked additionally for reaction forces:

- Is there a direction index?
- Is the index a single character?
- Is the index one of x, y, h(orizontal), v(ertical)?
- Does the index match the actual direction?

### Typical PRT

**Feedback variables:**


```
obj: stackjson_parse(objects);
[text, isOK]: fb_fix123(obj, names, i_fix123, "Einspannung bei B");
[ntext, nOK]: TBD
```

**PRT node 1** test for correct direction

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.

**PRT node 2** test for correct name

Algebraic test for `nOK = true` and feedback of `{@ntext@}` in the `false` branch (with penalty of 0.5).


### `fb_fix123(o, n, i, description)`

- `o` list of objects
- `n` names field
- `i` index of [["fix123"]] object
- `description` string with Text to identify the object for the user


```
fb_fix123(o, n, i, description):=block(
    [sname: o[i][2], txt: sconcat("<br>",description,": ")],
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
    /* Names match name of support? */
   if (sname # first(charlist( o[lf[1]][2] ))  ) then return([sconcat(txt, "Der Name \\(", n[lf[1]], "\\) passt nicht zum Name des Lagerpunktes."), false]), 
    if (sname # first(charlist( o[lf[2]][2] ))  ) then return([sconcat(txt, "Der Name \\(", n[lf[2]], "\\) passt nicht zum Name des Lagerpunktes."), false]),
    if (sname # last(charlist( o[lm[1]][2] ))  ) then return([sconcat(txt, "Der Name \\(", n[lm[1]], "\\) passt nicht zum Name des Lagerpunktes."), false]),
    /* everything should be ok here */
    return([sconcat(txt, "Reaktionskräfte \\(", n[lf[1]], ",", n[lf[2]], "\\) und Moment \\(", n[lm[1]], "\\) gefunden."),true])
);
```
