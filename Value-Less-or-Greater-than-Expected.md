### Question Variables

```
ltgt(%_sans, %_tans, %_tol) := block(
  if %_tans - %_sans > %_tol*%_tans then  return("Der Wert ist zu klein. "),
  if %_tans - %_sans < -%_tol*%_tans then  return("Der Wert ist zu gro&szlig;. "),
  "" );
```
### PRT Feedback variables: 

```
ttest: ltgt(sans, tans, tol);
```
### PRT branch
any branch of the tree where you want to place the feedback (use the first test by default):

```
{@ttest@}
```