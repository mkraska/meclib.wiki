[[FBD Generic Validation Feedback]]

### Helper functions and feedback for specific objects

These functions are defined in [fb_fbd.mac](https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_fbd.mac). To use them, include the macro file in the question variables 

    stack_include("https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_fbd.mac");

- [[angle()]] angle between two directional objects
- [[direction()]] Identify the direction of objects, e.g. for parallelity check
- [[moment_of_force()]] Moment of a [["force"]] object about a given point
- [[parallelp()]] Check if two directional objects are parallel


- [[Feedback for "fix1"]]
- [[Feedback for "fix12"]]
- [[Feedback for "fix123"]]
- [[Feedback for "fix13"]]
- [[Feedback for unidirectional supports]], [[fb_bar]], [[fb_bar_name]]
 
- [[Feedback for line loads]] 


### Duplicate Names

This is a temporary state of a function which finds duplicate names,
- `names` contents of the input field 
- `res` list of reserved names (perhaps used for external loads)
- `user` list of indices of supports (where reactions can appear)

```
fb_duplicates(%_names, %_res, %_user):=block( 
  [%_loi: [], %_unames, %_tmp: [], %_dup: [], %_i, %_n],
  /* user supplied names */
  for %_i in %_user do (
    if listp(%_names[%_i]) then %_loi: append(%_loi, %_names[%_i])
  ),
  return([%_loi, true]),
  %_unames: map(lambda([%_i], names[%_i]), %_loi),
  /* check for duplicates */
  for %_n in %_unames do (
    if member(%_n,%_tmp) 
      then %_dup: append(%_dup, [%_n]) 
      else %_tmp: append(%_tmp, [%_n])
  ),
  if not emptyp(%_dup) then return([castext("Der Name \\({@%_dup[1]@}\\) tritt mehrfach auf."), false]),
  ["", true]
);

```

### Activation/Deactivation 

`names[n]="show"` is true if element with index n is activated and false if not.

This can be used to check if all supports or distributed loads are de-activated.

The following snippet from the Feedback variables sets OK to true if the objects with numbers `i_bar1, i_bar2, i_bar3` are activated and the objects `i_A` and `i_B` are not.

    OK: is(
      names[i_bar1]="show" and 
      names[i_bar2]="show" and
      names[i_bar3]="show" and 
      names[i_A]   #"show" and
      names[i_B]   #"show");

Use AlgEquiv question test with OK as sans and true as tans.

In the true branch, say

    &nbsp;Die Systemgrenzen stimmen.

In the false branch, say

    &nbsp;Die Systemgrenzen stimmen nicht. Alle zum System gehörenden Teile bleiben aktiviert, die angrenzende Umgebung wird deaktiviert.

### Attached Forces and Moments

if a de-activated element has active forces or moments nearby, a list of indices is returned in the `names` list

