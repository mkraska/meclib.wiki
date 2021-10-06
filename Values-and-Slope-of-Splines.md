### Question Variables


Generic function for feedback on splines. The comparison is made usng 3 decimal places.


```
splinefeedback(%_sans,%_tans,%_x1,%_x2, tol):=block( [simp,%_s1,%_s2], 
  simp:true, 
  %_s1: string(%_x1),
  %_s2: string(%_x2),
  sconcat( "\\( \\in",  %_s1, "\\ldots ",  %_s2, "\\)",
     if abs(at(%_sans,x=%_x1) - at(%_tans,x=%_x1))>tol then sconcat("<br>Der Wert bei \\(", %_s1, "\\) stimmt nicht.") else "", 
     if abs(at(%_sans,x=%_x2) - at(%_tans,x=%_x2))>tol then sconcat("<br>Der Wert bei \\(", %_s2, "\\) stimmt nicht.") else "", 
     if abs(at(diff(%_sans,x),x=%_x1) - at(diff(%_tans,x),x=%_x1))>tol then sconcat("<br>Der Anstieg bei \\(", %_s1, "\\) stimmt nicht.") else "", 
     if abs(at(diff(%_sans,x),x=%_x2) - at(diff(%_tans,x),x=%_x2))>tol then sconcat("<br>Der Anstieg bei \\(", %_s2, "\\) stimmt nicht.") else "" ) );
```


### Feedback Variables

- `S_a1` function for the interactively modified spline (taken from the names input field, referenced by object index in the list)
- `a1` teachers solution
- `x1` x value for left bound
- `x2` x value for the right bound
- `tol` absolute tolerance for the function values and slope values

```
S_a1: names[4];
stext: splinefeedback(S_a1,a1,0,t1, tol);
```

### PRT Node

Test for identity of the curves:

AlgebraicEquivalence(S_a1, a1). The coefficients of the reference solution must be rounded to 3 decimal places. 

Display the interval and eventual hints on wrong values or wrong slope on either side of the interval. Use this in both branches of the node.

```
\(a \) für  \(t / \mathrm{s} \) {@stext@}
```