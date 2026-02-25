This is part of the [[FBD Example Question]] tutorial.

Previous step: [[FBD: Equations from Sketch]]
Next step: [[FBD: Reactions]]

Here we want to ask the student for input of the sums of forces and moments and check these against the system sketch. The feedback assumes that the correct answer can be represented without floating point numbers, because approximate equality of algebraic expressions is still to investigate.

![image](https://github.com/user-attachments/assets/f74beb88-93a7-4d20-95f8-71d1df538103)

The model answer is generated from the model answer system sketch.

### Question variables

Add the extraction of the sums from the system sketch. Note that this is only required for the question preview button "Fill in correct responses". For assessment of the equations, the reference answer is dynamically generated from the actual free body diagram.

```
GG: sum_xyM(tansdata,tansnames,tansnames[i_P],a);
```

### Question text

Add instructions and input and feedback specifiers.

```
**Gleichgewichtsbedingungen**

Geben Sie die Summe der Kräfte in \\\(x\\\)- und \\\(y\\\)-Richtung sowie die Summe der Momente um einen von Ihnen mit dem blauen Fadenkreuz gewählten Bezugspunkt an. Geprüft wird, ob das zu Ihrem Freischnitt passt.

<p>\(\Sigma F_x=\) [[input:GGx]] [[validation:GGx]] [[feedback:GGx]]</p>
<p>\(\Sigma F_y=\) [[input:GGy]] [[validation:GGy]] [[feedback:GGy]]</p>
<p>\(\Sigma M_\oplus=\) [[input:GGM]] [[validation:GGM]] [[feedback:GGM]]</p>
```

- Verify the question and update the form

### Inputs GGx, GGy, GGM

| Field | Value |
|-- |--|
| Input type | Algebraic |
|Model answer | `GG[1]`,`GG[2]`,`GG[3]` |
|Insert stars | Insert stars for spaces only | (this is consistent with the name editing in Meclib)
| Syntax hint | Ausdruck |
| Hint attribute | Placeholder |
| Forbid floats | Yes |
| Show the validation | Yes, compact |

### PRTs GGx, GGy, GGM

- Feedback style: Compact
- Set format of the feedback texts to HTML

**Feedback variables**

Here we generate the reference answer (TAns) from the actual state of the system sketch (the free body diagram).

```
obj: stackjson_parse(objects);
GG: sum_xyM(obj,names,names[i_P],a);
```

Test for algebraic equivalence of
- `GGx` versus `GG[1]`
- `GGy` versus `GG[2]`
- `GGM` versus `GG[3]`

**Node 1 false feedback**

Use these lines in the respective PRTs
```
{@fb_vars(GGx,GG[1],listofvars(GGx))@}
{@fb_vars(GGy,GG[2],listofvars(GGy))@}
{@fb_vars(GGM,GG[3],listofvars(GGM))@}
```

### Check

- Save and continue editing, Preview
- Fill in correct responses, Check.
