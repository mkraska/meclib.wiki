STACK 4.6 (20240603) contains JSXGraph 1.8.0.

### Observed problems

- STACK has now an option to set the decimal separator. If that is set to comma (`,`) then the algebraic input field (names) requires appropriate formatting. 

### Decimal Separator

Meclib has been updated such that the JSXGraph block respects the setting for the decimal separator (format of coordinate display in the infobox and axes tick labels).

Interactive graphics obtain the decimal separator setting from the properties of the `names` input field.

Non-interactive graphics get the setting by injection of `{#stackfltsep#}`. In these cases, the generic JSXGraph block has to be updated in the question.
(see [[MecLib Question Setup]]).

### Axes and Grid

The reversed axes example does not work any more.

`[`
    `[ "grid", "x","y", 2,-3,-1,2, 40 ],`
    `[ "fix12", "A", [1,1], 0]`
`]`

The axes are behind the grid. Fix layer organization.