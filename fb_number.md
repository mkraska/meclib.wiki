### Feedback function for numeric input.

This function performs the following checks with numbers:
- Is the value off by exactly an integer power of 10? This indicates correct mantissa and problems with unit conversion. [[Mantissa Check]]
- is the sign correct? [[Check of Sign]]
- % deviation, see also [[Feedback on Numeric Precision]]
- if teacher's answer is zero and student's answer is not, a complaint is issued (absolute value too large).

`fb_number(sans, tans, tol)`
- `sans` student's answer, 
- `tans` teacher's answer,
- `tol` relative tolerance for the mantissa. If it is zero and `tans` is nonzero, then the relative deviation is shown (for use in the true branch of the PRT)

### Question variables

```
fb_number(%_snum, %_tnum, %_tol) := block([],
  /* if tol=0 just indicate deviation */
  if %_tol=0 and %_tnum # 0 then return(sconcat(" Abweichung: ", float( round((%_snum-%_tnum)/abs(%_tnum)*1000)/10) , "%")),
  /* special feedback if teacher's answer is zero */
  if (%_tnum+1.0 = 1.0) and (%_snum+1.0 # 1.0)  then return(" Der Wert ist betragsm&auml;&szlig;ig zu gro&szlig;."),
  /* check of the sign */
  if %_snum/%_tnum <0 then return(" Pr&uuml;fen Sie das Vorzeichen."),
  /* Mantissa check */
  if abs(round( log(abs(%_snum/%_tnum))/log(10))-log(abs(%_snum/%_tnum))/log(10)) < (log(1+%_tol)/log(10))
  then return(" Die Mantisse stimmt, die Zehnerpotenz weicht aber um mindestens eine Gr&ouml;&szlig;enordnung ab. Pr&uuml;fen Sie Ihre Einheitenumrechnung. ") 
/* general hint on precision */
  else return(sconcat(" Abweichung: ", float( round((%_snum-%_tnum)/abs(%_tnum)*1000)/10) , "%")), 
"");
```
### PRT

Put this to the feedback text of the `false` branch of the first node.

    {@fb_number(sans, tans, tol)@}

In the  `true` branch of the first set the tolerance to zero, otherwise the feedback may be wrong.

    {@fb_number(sans, tans, tol)@}


You could pre-calculate the value in the feedback variables, but that doesn not reliably avoid empty checks (with no feedback)


