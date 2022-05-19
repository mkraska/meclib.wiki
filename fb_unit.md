### Feedback function for units input.

This function performs the following checks with units:
- Is the value off by exactly an integer power of 10? This indicates correct mantissa and problems with unit conversion. [[Mantissa Check]]
- is the sign correct? [[Check of Sign]]
- % deviation, see also [[Feedback on Numeric Precision]]
- if teacher's answer is zero and student's answer is not, a complaint is issued (absolute value too large).

`fb_unit(sans, tans, tol)`
- `sans` student's answer, 
- `tans` teacher's answer,
- `tol` relative tolerance for the mantissa.

Examples for the tolerance: 



### Question variables

```
fb_unit(%_sans, %_tans, %_tol) := block([%_snum, %tnum],
  %_snum: stack_units_nums(stack_unit_si_to_si_base(%_sans)),
  %_tnum: stack_units_nums(stack_unit_si_to_si_base(%_tans)),
  /* special feedback if teacher's answer is zero */
  if %_tnum+1.0=1.0  then return(" Der Wert ist betragsm&auml;&szlig;ig zu gro&szlig;."),
  /* check of the sign */
  if %_snum/%_tnum <0 then return(" Pr&uuml;fen Sie das Vorzeichen."),
  /* Mantissa check */
  if abs(round( log(abs(%_snum/%_tnum))/log(10))-log(abs(%_snum/%_tnum))/log(10)) < (log(1+%_tol)/log(10))
  then return(" Die Mantisse stimmt, die Zehnerpotenz weicht aber um mindestens eine Gr&ouml;&szlig;enordnung ab. Pr&uuml;fen Sie Ihre Einheitenumrechnung. ") 
/* general hint on precision */
  else return(sconcat(" Der Wert weicht um ", float( round((%_snum-%_tnum)/abs(%_tnum)*1000)/10) , "% ab")), 
[%_snum,%_tnum] );
```
### PRT

Put this to the feedback text of the `false` branch of the first node.

    {@fb_unit(sans, tans, tol)@}

You could pre-calculate the value in the feedback variables, but that doesn not reliably avoid empty checks (with no feedback)


