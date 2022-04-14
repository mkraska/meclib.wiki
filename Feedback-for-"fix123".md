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
### `fb_fix123_name(o, n, i)`

- `o` list of objects
- `n` names field
- `i` index of [["fix12"]] object

```
fb_fix123_name(o,i):=block();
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

