 Based on this [Github issue](https://github.com/maths/moodle-qtype_stack/issues/662).
 See also this [Moodle forum post](https://moodle.org/mod/forum/discuss.php?d=424219#p1708698).
 
```
spurious(%_tans,%_sans) := block([%_tansvar,%_sansvar,%_extras,simp],
  simp: true, /* Extract vars with simp:true does mean that "x/x+y" -> [y] */
  %_sansvar: setify(listofvars(%_sans)),
  %_tansvar: setify(listofvars(%_tans)),
  %_extras: setdifference(%_sansvar, %_tansvar),
  if length(%_extras) > 0 then 
    return( [ "<br>Unerwartete Variable: ", %_extras ] ),
   ["", {} ] );

missing(%_tans,%_sans) := block([%_tansvar,%_sansvar,%_missing, simp],
  simp: true, /* Extract vars with simp:true does mean that "x/x+y" -> [y] */
  %_sansvar: setify(listofvars(%_sans)),
  %_tansvar: setify(listofvars(%_tans)),
  %_missing: setdifference(%_tansvar, %_sansvar),
  if length(%_missing) > 0 then 
    return( [ "<br>Erwartete Variable: ",    %_missing ] ),
   ["", {} ] );
```
**PRT**

Feedback variables: 

```
stest: spurious(tans, sans);
mtest: missing(tans, sans);
varsOK: is(stest[1]="") and is(mtest[1]="");
```
`varsOK` is true if no missing or spurious variables are detected.

Put this in any branch of the tree where you want to place the feedback (use the first test by default):

```
{@stest[1]@}{@stest[2]@}
{@mtest[1]@}{@mtest[2]@}
```