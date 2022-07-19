### Feedback function for units input.

This function performs the following checks with units:
- Is the value off by exactly an integer power of 10? This indicates correct mantissa and problems with unit conversion. [[Mantissa Check]]
- is the sign correct? [[Check of Sign]]
- % deviation, eventually in discrete steps. See also [[Feedback on Numeric Precision]]
- if teacher's answer is zero and student's answer is not, a complaint is issued (absolute value too large).

`fb_unit(sans, tans, tol, levels )`
- `sans` student's answer, 
- `tans` teacher's answer,
- `tol` relative tolerance for the mantissa. Set it to zero to avoid the tests and just display the deviation.
- `levels` (optional) list of threshold values for the feedback on precision. If given as `[0.5, 1, 10, 100]` then the feedback for a deviation of 2,5% will say "deviation at least 1%". If it is less then the lowest value, then the relative deviation is given just as if the argument were not given at all. So it makes sense to use the tolerance for correct values as the lowest threshold value (usually 0.5% or 0.005).


### Question variables

```
fb_unit(%_sans, %_tans, %_tol, [%_levels]) := block([%_snum, %_tnum, %_oom, %_mnt, %_diff],
  %_snum: stack_units_nums(stack_unit_si_to_si_base(%_sans)),
  %_tnum: stack_units_nums(stack_unit_si_to_si_base(%_tans)),
  /* if tol=0 just indicate deviation */
  if %_tol=0 and %_tnum # 0 then return(sconcat(" Abweichung: ", float( round((%_snum-%_tnum)/abs(%_tnum)*1000)/10) , "%")),
  /* special feedback if teacher's answer is zero */
  if %_tnum+1.0=1.0  then return(" Der Wert ist betragsm&auml;&szlig;ig zu gro&szlig;."),
  /* check of the sign */
  if %_snum/%_tnum <0 then return(" Pr&uuml;fen Sie das Vorzeichen."),
  /* go back if error is less than tolerance */
  if abs((%_snum-%_tnum)/%_tnum) < %_tol then return(sconcat(" Abweichung: ", float( round((%_snum-%_tnum)/abs(%_tnum)*1000)/10) , "%")), 
  /* OoM and mantissa error */
  %_oom: log(abs(%_snum/%_tnum))/log(10),
  %_mnt: 10^( %_oom - round(%_oom)),
  /* Mantissa check */
  if abs(1-%_mnt) <%_tol and abs(%_oom)>0.1 then 
    return(" Die Mantisse stimmt, die Zehnerpotenz weicht aber um mindestens eine Gr&ouml;&szlig;enordnung ab. Pr&uuml;fen Sie Ihre Einheitenumrechnung. ") 
  /* feedback on precision */
  else ( 
    if length(%_levels)>0 then  /* get level */
        %_diff: sublist (%_levels[1], lambda ([x], x<=abs(%_snum-%_tnum)/abs(%_tnum)*1000/10)) 
    else %_diff: [],
    if not emptyp(%_diff) then  /* feedback restricted to predefined levels */
        if abs(%_snum)<abs(%_tnum) then
        return(sconcat(" Der Betrag ist um mindestens ", last(%_diff) , "% zu klein.")) else
        return(sconcat(" Der Betrag ist um mindestens ", last(%_diff) , "% zu gro&szlig;."))  
 else /* general feedback on deviation */
    return(sconcat(" Abweichung: ", float( round((%_snum-%_tnum)/abs(%_tnum)*1000)/10) , "%.")))
[%_snum,%_tnum] );
```
### PRT



Put this to the feedback text of the `false` branch of the first node.

    {@fb_unit(sans, tans, tol)@}

    {@fb_unit(sans, tans, tol, [0.5, 1,5,20, 100])@}

In the `true` branch of the first node, use this to suppress the tests and just display the deviation:

    {@fb_unit(sans, tans, 0)@}


You could pre-calculate the value in the feedback variables, but that doesn not reliably avoid empty checks (with no feedback)


