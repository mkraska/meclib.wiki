It is desirable to have unit checks for the meclib objects and the feedback functions.
- Integrity check when STACK or JSXGraph are updated
- Documentation of the expected behaviour

### STACK questions as unit tests

There are two examples for such questions:

- QA01: unit test for [[fb_unit]]
- QA02: unit test for [[fb_bar_name]]

These unit tests compare the calculated feedback texts with reference texts. This can be done using the AlgEquiv answer test in response trees.

To compare castext() expressions, STACK 4.4.2 is required. 

The two unit tests can be found in the [[Demo Moodle Course]].  
