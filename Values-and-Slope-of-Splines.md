`[text, isOK]: fb_spline(sans, tans, x1, x2, fx)`

- `text` Feedback text, consists of the range indication in the first line and eventual messages in the subsequent lines.
- `isOK` (boolean), test result
- `sans`, `tans` (expression) polynomial representation of the spline. The polynomials are in unscaled grid coordinates. For static (non-randomized) tasks you can set the curves to the correct state and get the corresponding `tans` from the `names` response in the question preview (response history). The polynomials are in unscaled grid coordinates. 
- `x1`, `x2` (numbers) boundaries of the x-range in local coordinates (offset and scale as set by [["spline"]])
- `fx` scale factor for x direction, for internal conversion of local min/max coordinates to grid coordinates

The test consists of checking the value and the slope at the boundaries with tolerance of 0.02 in grid coordinates.

### Question Variables


Generic function for feedback on splines. The comparison is made usng  decimal places.


```
fb_spline(%_sans,%_tans,%_x1,%_x2, %_f):=block( [simp,%_s1,%_s2, %_ftol, %_dtol, %_OK, %_txt], 
  simp:true, 
  %_OK: true,
  %_ftol: 0.02,
  %_dtol: 0.02,
  %_s1: string(%_x1),
  %_s2: string(%_x2),
  %_txt: sconcat( " zwischen \\(",  %_s1, "\\) und \\(",  %_s2, "\\)"),
  if abs(at(%_sans,x=%_x1/%_f) - at(%_tans,x=%_x1/%_f)) > %_ftol then 
        ( %_OK: false, %_txt: sconcat(%_txt, "<br>Der Wert bei \\(", %_s1, "\\) stimmt nicht.")), 
  if abs(at(%_sans,x=%_x2/%_f) - at(%_tans,x=%_x2/%_f)) > %_ftol then 
        ( %_OK: false, %_txt: sconcat(%_txt, "<br>Der Wert bei \\(", %_s2, "\\) stimmt nicht.")),
  if abs(at(diff(%_sans,x),x=%_x1/%_f) - at(diff(%_tans,x),x=%_x1/%_f)) > %_dtol then 
        ( %_OK: false, %_txt: sconcat(%_txt, "<br>Der Anstieg bei \\(", %_s1, "\\) stimmt nicht.")), 
  if abs(at(diff(%_sans,x),x=%_x2/%_f) - at(diff(%_tans,x),x=%_x2/%_f)) > %_dtol then 
        ( %_OK: false, %_txt: sconcat(%_txt, "<br>Der Anstieg bei \\(", %_s2, "\\) stimmt nicht.")), 
  [%_txt,%_OK]);
```


### Feedback Variables

Provide a PRT for each [["spline"]] object. Student's answer is obtained from the `names` field of the corresponding [["spline"]] object.

```
S_Q1: names[i_Q1];
[text, isOK]: fb_spline(S_Q1,Q1,0,0.5, 0.25);
```

### PRT Node

Test for identity of the curves:

`AlgebraicEquivalence(isOK, true)`.

Use this in both branches of the node. 

```
\(Q \) für  \(x /L\) {@text@}
```

### Example: TM1 09 05

![image](https://user-images.githubusercontent.com/12987918/168266963-2aac2c0d-94aa-4195-a858-4da1ee283b57.png)
