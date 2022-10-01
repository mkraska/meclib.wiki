Here we collect procedures for creating feedback in STACK questions (with or without MecLib).

### Feedback for numeric input

- [[fb_number]] generic feedback for numeric input
- [[Value Less or Greater than Expected]] 
- [[Feedback on Numeric Precision]]

### Feedback for numeric input with units

- [[fb_unit]] generic feedback function for unit input
- Correct base units? (is done with UnitRelative and Co)
- Is the value provided strictly numeric (not an un- or just partly simplified expression)? (how to do this?) -> for numeric input only, you have the extra options `intnum` and `floatnum`
- [[Value Less or Greater than Expected]] 
- [[Mantissa Check]] Is the result off by an order of magnitude? 
- [[Check of Sign]] Is the sign correct? This is less trivial than it seems.
- [[Zero values with units]] How to handle unit inputs where the result could possibly be zero?

### Feedback for symbolic input

- [[fb_vars]] Missing and spurious variables and check for correct coefficients 
- [[Correct Coefficient of Variables]]
- [[fb_dim]] correct dimension (simplifies to the same base unit)? This requires specification of units for each variable. ([forum discussion](https://moodle.org/mod/forum/discuss.php?d=406908#p1673135), [Github issue](https://github.com/maths/moodle-qtype_stack/issues/665))
- off by a numeric factor? (note, expressions aren't necessarily products)

### Feedback for interactive graphical input

- [[Sums of Forces and Moments]]
- [[Feedback for Free Body Diagrams]]
- [[Values and Slope of Splines]]
- [[Data Extraction]]
- [[Logics of Reaction Assignment]]

### Other special purpose feedback

- [[fb_HAG]] feedback rectangular triangles (hypothenuse too short or too long)
- [[Matrix Feedback]]

### Input and validation issues

- Impossible input: `F_1x` is not allowed ([STACK issue #792](https://github.com/maths/moodle-qtype_stack/issues/792))
- ambiguous validation: `x0` and `x_0` ([forum discussion](https://moodle.org/mod/forum/discuss.php?d=412362)). Recommendation: always use `x_0` in question variables and in input instructions. Eventually forbid the underscore-less versions at input level.
- ambiguous validation: `f(x)` and `f*x` ([forum discussion](https://moodle.org/mod/forum/discuss.php?d=412082))
- ambiguous validation: `a.b` and `a*b` ([forum discussion](https://moodle.org/mod/forum/discuss.php?d=430424))
- wrong validation: `1 *N` as `1^N` ([forum discussion](https://moodle.org/mod/forum/discuss.php?d=397717))
- compound symbols like <img src="https://render.githubusercontent.com/render/math?math=\delta\varphi"> in input and validation ([forum discussion](https://moodle.org/mod/forum/discuss.php?d=414174))
- display of expressions (formatting), [forum discussion](https://moodle.org/mod/forum/discuss.php?d=413914)
- handling of derivatives in input ([forum discussion](https://moodle.org/mod/forum/discuss.php?d=413723))
- input of pure integers or floats ([forum diskussion](https://moodle.org/mod/forum/discuss.php?d=405460))
- refusal of `-1*cm` in "units" input. Use `stackunit(var, unit)` instead of `var*unit` in the model answer field to avoid this.  ([github issue](https://github.com/maths/moodle-qtype_stack/issues/782))
