Checks for missing and spurious vars and if none are found, checks for the terms with variables from a given set. 

Application: feedback for equillibrium conditions (sums of forces or moments).

**Issue:** This does not work for special names like `alpha`, they aren't converted properly to TeX.
 
Based on this [Github issue](https://github.com/maths/moodle-qtype_stack/issues/662).
 See also this [Moodle forum post](https://moodle.org/mod/forum/discuss.php?d=424219#p1708698).

### Question Variables

```
fb_vars(%_sans,%_tans,%_vars) := block([%_tansvar,%_sansvar,%_extras, %_missing,simp, %_txt],
    simp: true, /* Extract vars with simp:true does mean that "x/x+y" -> [y] */
    txt: "",
    %_sansvar: setify(listofvars(%_sans)),
    %_tansvar: setify(listofvars(%_tans)),
    /* Check for spurious (extra) vars */
    %_extras: setdifference(%_sansvar, %_tansvar),
    if length(%_extras) > 0 then 
    txt: sconcat(txt," Unerwartete Variable: \\(", stack_disp_comma_separate(listify(%_extras)), "\\)." ),
    /* Check for missing vars */
    %_missing: setdifference(%_tansvar, %_sansvar),
    if length(%_missing) > 0 then 
    txt: sconcat(txt," Erwartete Variable: \\(", stack_disp_comma_separate(listify(%_missing)), "\\). " ),
    /* if set of vars is ok, then check for the terms with vars from given list (%_vars). */ 
    if txt#"" then return(txt),
    L: sublist (%_vars, lambda ([x], diff(%_sans-%_tans, x)#0)),
    if length(L)=0 then return( ""),
    if length(L)=1 then return(sconcat(" Pr&uuml;fen Sie den Term mit \\(", L[1], "\\).")),
    return(sconcat(" Pr&uuml;fen Sie die Terme mit \\(",stack_disp_comma_separate(L ), "\\).")),
  "" );
```

### Feedback Variables

`txt: fb_vars(sans, tans, vars);`

Checks for missing and spurious vars by comparing the lists of variables in `tans` and `sans`. If they match, then compares the terms with the variables in `vars`. Provide an empty list if you don't want this check.

### Feedback Node

`{@txt@}`

You also can put the function call directly into the false branch of the PRT.

`{@fb_vars(sans, tans, vars)@}`

If you don't want a comparison of coefficients:

`{@fb_vars(sans, tans, [])@}`

If you want to check the coefficients of all variables:

`{@fb_vars(sans, tans, listofvars(tans))@}`