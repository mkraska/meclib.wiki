### Feedback function for units input.

This function performs the following checks with units (see [[fb_vars]] and [[fb_number]] for other functions):
- Do the units match? This is redundant to the UnitsRelative answer test. 
- Is the value off by exactly an integer power of 10? This indicates correct mantissa and problems with unit conversion. [[Mantissa Check]]
- Is the sign correct? [[Check of Sign]]
- If `tol` is 0 or the deviation is less than `tol`: display % deviation with one decimal place.
- If teacher's answer is zero and student's answer is not: Absolute value of the response is too big.
- If student's answer is zero and teacher's answer is not: Absolute value of the response is too small.
- Otherwise display % deviation with one significant digit (e.g. at least 0.01% or 0.3% or 30% deviation)


`fb_unit(sans, tans, tol)` Returns the text to be displayed for feedback.

`fb_unitOK(sans, tans, tol)` Returns the test result (true or false).

- `sans` student's answer, 
- `tans` teacher's answer,
- `tol` relative tolerance for the mantissa. Set it to zero to avoid the tests and just display the deviation.

### Question variables

```
stack_include("https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_value.mac");
```
### PRT

- Set `simp` to `false`. This enables input like `0*kg` to keep the unit factor for feedback.
- Use a UnitRelative answer test with suppressed feedback (unit mismatch is handled by the feedback function).

Put this to the feedback text of the `false` branch of the first node.

    {@fb_unit(sans, tans, tol)@}

In the `true` branch of the first node, use this to suppress the tests and just display the deviation:

    {@fb_unit(sans, tans, 0)@}


You could pre-calculate the value in the feedback variables, but that doesn not reliably avoid empty checks (with no feedback)

### QA

see test question [fb_unit unit test](https://github.com/mkraska/meclib/blob/main/demo_questions/fb_unit%20unit%20test.xml)

<img width="500" alt="image" src="https://user-images.githubusercontent.com/12987918/196044562-4944ca70-c51d-45f7-8526-874a2349a985.png">


