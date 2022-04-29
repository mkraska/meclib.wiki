### Feedback function for units input.

This function performs the following checks with units:
- Is the value off by exactly an integer power of 10? This indicates correct mantissa and problems with unit conversion. [[Mantissa Check]]
- is the sign correct? [[Check of Sign]]

`fb_unit(sans, tans, tol)`
- `sans` student's answer, 
- `tans` teacher's answer,
- `tol` absolute tolerance for the deviation of the `log(sans/tans)` from an integer value

### Question variables

```
fb_unit(%_sans, %_tans, %_tol) := block([%_txt: "", %_snum, %tnum],
  %_snum: stack_units_nums(stack_unit_si_to_si_base(%_sans)),
  %_tnum: stack_units_nums(stack_unit_si_to_si_base(%_tans)),
  /* Mantissa check */
  if abs(round( log(abs(%_snum/%_tnum))/log(10))-log(abs(%_snum/%_tnum))/log(10)) <%_tol
  then  %_txt: sconcat(%_txt, "<br>Die Mantisse stimmt, die Zehnerpotenz weicht aber um mindestens eine Gr&ouml;&szlig;enordnung ab. Pr&uuml;fen Sie Ihre Einheitenumrechnung. "),
  if %_snum/%_tnum <0 then %_txt: sconcat(%_txt, "<br>Pr&uuml;fen Sie das Vorzeichen."),
 %_txt );

```

### PRT

Put this to the feedback text of the `false` branch of the first node.

`{@fb_unit(sans, tans, tol)@}`