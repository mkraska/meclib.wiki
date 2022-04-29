### Feedback for symbolic input

`txt: fb_vars(sans, tans, vars);`

Checks for missing and spurious vars by comparing the lists of variables in `tans` and `sans`. If they match, then compares the terms with the variables in `vars`. Provide an empty list if you don't want this check.

- `sans` student's answer (usually the same as in the PRT node)
- `tans` teacher's answer (usually the same as in the PRT node)
- `vars` list with vars, for which a check of coefficient is made. If not needed, set it to `[]`.

![image](https://user-images.githubusercontent.com/12987918/165973610-e0f20dfd-3a37-4333-a60e-4766378e13b7.png)


Application: feedback for equillibrium conditions (sums of forces or moments).

Based on this [Github issue](https://github.com/maths/moodle-qtype_stack/issues/662).

 See also this [Moodle forum post](https://moodle.org/mod/forum/discuss.php?d=424219#p1708698).

https://github.com/maths/moodle-qtype_stack/issues/793 discusses if this could become a STACK answer test.

## STACK 4.3

**Issue:** This does not work for special names like `alpha`, they aren't converted properly to TeX. Solved in 4.4, see below.
 

### Question Variables

```
fb_vars(%_sans,%_tans,%_vars) := block([%_tansvar,%_sansvar,%_extras, %_missing,simp, %_txt],
    simp: true, /* Extract vars with simp:true does mean that "x/x+y" -> [y] */
    %_txt: "",
    %_sansvar: setify(listofvars(%_sans)),
    %_tansvar: setify(listofvars(%_tans)),
    /* Check for spurious (extra) vars */
    %_extras: setdifference(%_sansvar, %_tansvar),
    if length(%_extras) > 0 then 
    %_txt: sconcat(%_txt," Unerwartete Variable: \\(", stack_disp_comma_separate(listify(%_extras)), "\\)." ),
    /* Check for missing vars */
    %_missing: setdifference(%_tansvar, %_sansvar),
    if length(%_missing) > 0 then 
    %_txt: sconcat(%_txt," Erwartete Variable: \\(", stack_disp_comma_separate(listify(%_missing)), "\\) (<code>", stack_disp_comma_separate(listify(%_missing)), "</code>)."  ),
    /* if set of vars is ok, then check for the terms with vars from given list (%_vars). */ 
    if %_txt # "" then return(%_txt),
    L: sublist (%_vars, lambda ([x], diff(%_sans-%_tans, x)#0)),
    if length(L)=0 then return( ""),
    if length(L)=1 then return(sconcat(" Pr&uuml;fen Sie den Term mit \\(", L[1], "\\).")),
    return(sconcat(" Pr&uuml;fen Sie die Terme mit \\(",stack_disp_comma_separate(L ), "\\).")),
  "" );
```

### Feedback Variables



### Feedback Node

`{@txt@}`

You also can put the function call directly into the false branch of the PRT.

`{@fb_vars(sans, tans, vars)@}`

If you don't want a comparison of coefficients:

`{@fb_vars(sans, tans, [])@}`

If you want to check the coefficients of all variables:

`{@fb_vars(sans, tans, listofvars(tans))@}`

## STACK 4.4

Here, we have the `castext()` function and the `[[castext /]]` block.

```
fb_strip_list(_list_of_things):= castext("[[define _first='true'/]][[foreach _thing='_list_of_things']][[if test='not _first']], [[else]][[define _first='false'/]][[/if]]{@_thing@}[[/foreach]]"); /* function proposed by Matti Harjula 2022 04 10 */

fb_vars(%_sans,%_tans,%_vars) := block([%_tansvar,%_sansvar,%_extras, %_missing,simp, %_txt],
    simp: true, /* Extract vars with simp:true does mean that "x/x+y" -> [y] */
    %_txt: castext(""),
    %_sansvar: setify(listofvars(%_sans)),
    %_tansvar: setify(listofvars(%_tans)),
    /* Check for spurious (extra) vars */
    %_extras: setdifference(%_sansvar, %_tansvar),
    if length(%_extras) > 0 then (
      %_txt: castext_concat(%_txt, castext(" Unerwartete Variable: ") ),
      %_txt: castext_concat(%_txt, fb_strip_list(listify(%_extras)) ),
      %_txt: castext_concat(%_txt, castext("." ) ) ),
    /* Check for missing vars */
    %_missing: setdifference(%_tansvar, %_sansvar),
    if length(%_missing) > 0 then  (
      %_txt: castext_concat(%_txt, castext(" Erwartete Variable: ") ),
      %_txt: castext_concat(%_txt, fb_strip_list(listify(%_missing)) ),
      %_txt: castext_concat(%_txt, castext("." ) ) ),
    if %_txt # castext("") then return(txt),
    /* if set of vars is ok, then check for the terms with vars from given list (%_vars). */ 
    L: sublist (%_vars, lambda ([x], diff(%_sans-%_tans, x)#0)),
    if length(L)=0 then return(%_txt),
    if length(L)=1 then return( castext(" Pr&uuml;fen Sie den Term mit {@L[1]@}.") ),
    %_txt: castext_concat( castext(" Pr&uuml;fen Sie die Terme mit "), fb_strip_list(L) ), 
    castext_concat(txt, castext(".") ) 
);
```

This is how to place the feedback in a html field of a PRT node:

`[[castext evaluated="fb_vars(S_Fx, Fx, [F_1, F_2])" /]]`