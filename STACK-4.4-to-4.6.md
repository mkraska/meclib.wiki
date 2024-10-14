STACK 4.6 (20240603) contains JSXGraph 1.8.0.

### Observed problems

- STACK has now an option to set the decimal separator. If that is set to comma (`,`) then the algebraic input field (names) requires appropriate formatting. 

### Decimal Separator

This is a comment to issue #1070 of the STACK github repository.

The problem pops up with [Meclib](https://github.com/mkraska/meclib/wiki/STACK-4.4-to-4.6). Meclib uses  an algebraic input field and a text input field for interaction between STACK and JSXGraph. 

The text input works without problem if the decimal separator is set to comma. Yet the algebraic input has to be adjusted.

Is there any way for the CAS to know what decimal separator setting is used in the question? If I convey that setting to JSXGraph, the content of the algebraic field could be formatted appropriately.

If a "forgiving" scheme for handling decimal separators would be implemented in STACK, there would be no need for action at all on Meclib side. The discussion in the documentation indicates that this could be possible.

So before I can convert my question bank to comma as decimal separator I have to
- Wait for a forgiving separator handling in STACK or
- Implement a settings-specific return value from JSXGraph in the algebraic field. 

In the case of availability of a "forgiving" separator handling scheme I would strongly vote for making this scheme the default in STACK questions. In this case, no changes would have to be made to the questions and still the local separator scheme can be used.

Yet, it remains to make the JSXGraph display consistent with the setting (axes labels, info box with coordinate values). But that is not a STACK issue.

### Axes and Grid

The reversed axes example does not work any more.

`[`
    `[ "grid", "x","y", 2,-3,-1,2, 40 ],`
    `[ "fix12", "A", [1,1], 0]`
`]`

The axes are behind the grid. Fix layer organization.