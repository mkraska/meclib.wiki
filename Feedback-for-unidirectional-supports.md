This feedback function can be used with any unidirectional support ([["bar"]], [["dashpot"]], [["springt"]], [["springc"]], [["fix1"]], [["rope"]]).
These supports are to be replaced by a single [["force"]].

Checks done by the `fb_unidir()`:

- Is the object really of unidirectional type (just for developers)?
- Is the object deactivated?
- Has meclib found any reactions by proximity check?
- Is there exactly one reaction?
- Is the reaction of type [["force"]]?
- Is the reaction normal to the direction of unconstrained translation?

Example question: FBD Tutorial Parallelführung (I) at [abacus.aalto.fi/develop/4.4beta](https://abacus.aalto.fi/develop/4.4beta)

![image](https://user-images.githubusercontent.com/12987918/167032590-29fb587d-4098-464f-abdc-11c83979358a.png)

Point A has a unidirectional support formed by a bar and a pinned support.

There is no dedicated name checking, as the force name doesn't need to follow particular rules.

See [[Feedback for "fix1"]] for more specific feedback, in particular name checking. 

### Typical PRT

**Feedback variables:**

```
obj: stackjson_parse(objects);
[text, isOK]: fb_unidir(obj, names, i_A, "Lagerung bei A");

```
**PRT node 1** test for correct direction

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.

### `[txt, isOK]: fb_unidir(o, n, i, description)`

- `txt` feedback text
- `isOK` flag for test result
- `o` list of objects
- `n` names field
- `i` index of `fix1` object
- `description` string with Text to identify the object for the user

**Requires: [[parallelp()]]**

```
fb_unidir(o, n, i, description):=block(
    [txt, R], txt: sconcat("<br>",description),
    /* Is object i an unidirectional support? */
    if not member(o[i][1], ["bar", "dashpot", "springt", "springc", "fix1", "rope"]) 
    then return ([sconcat(txt, "object ", string(i), "(",o[i][1],") is not an unidirectional support."), false]),
    /* Is object i de-activated */ 
    if ( last(o[i]) # "hide") then return ([sconcat(txt, " ist nicht deaktiviert."), false]),
    /* Any reactions found at i? */
    if not listp(n[i]) or n[i]=[] then return([sconcat(txt, "Keine Reaktion gefunden."), false]),
    /* Exactly 1 reaction found? */
    if (length(n[i]) > 1) then return( [sconcat(txt, "Mehr als eine Reaktion gefunden."), false]),
    /* Is the reaction a force? */
    if ( o[n[i][1]][1] # "force" ) then return ([sconcat(txt, "Die Reaktion muss eine Kraft sein."),false]),
    R: o[n[i][1]], 
    /* Is the force normal to the support? */
    if not parallelp(R, o[i]) then return ([sconcat(txt, "Die Reaktion \\(", R[2], "\\) hat nicht die richtige Richtung."),false]),
    /* everything should be ok here */
    return([sconcat(txt, "Reaktion \\(", R[2], "\\) gefunden."),true])
);
```