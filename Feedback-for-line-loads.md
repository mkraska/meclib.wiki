[["q"]] is line load with constant or linearly varying (trapezoidal) distribution. It is replaced by one or two resultant forces. Two forces may be convenient, if a trapezoidal distribution is mentally split into a constant and a triangualar part.

Checks done by `fb_fix13()`:

- Is the object really of type [["q"]] (just for developers)?
- Is the object deactivated?
- Has meclib found any reactions by proximity check?
- Are more than two reactions?
- Are both reactions of type [["force"]]?
- Is the resultant force correct?
- If it is a single reaction, is the position correct?
- Is the resultant moment correct?

Example question: "FBD Tutorial Streckenlastresultierende (I)" at [abacus.aalto.fi/develop/4.4beta](https://abacus.aalto.fi/develop/4.4beta)

![image](https://user-images.githubusercontent.com/12987918/167019670-636f3960-8aa1-46a2-9976-998219746fa4.png)


### Typical PRT

**Feedback variables:**


```
obj: stackjson_parse(objects);
[text, isOK]: fb_q(obj, names, i_fix13, "Streckenlast: ");
```

**PRT node 1** 

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.


### [txt, isOK]: `fb_q(o, n, i, description)`

- `txt` feedback text
- `isOK` correctness flag
- `o` list of objects
- `n` names field
- `i` index of [["fix13"]] object
- `description` string with Text to identify the object for the user

```
fb_q(o, n, i, description):=block(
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

