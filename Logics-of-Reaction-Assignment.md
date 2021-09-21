How do we detect which force or moment is a replacement for what support or connection?

### In Meclib

In Meclib, a proximity check is made for active forces (start and end point) and active moments (center point).

For isolated supports, this is sufficient for assignment.

Ambiguities arise in the case that multiple supports apply to a single point, e.g. the nodes of a truss or multiple ropes or bars.

The ambiguity can be reduced by 

- checking for parallelity condition (this won't help in a truss with parallel bars at the same node)
- name checking (is the name of the support part of the reaction name? Is the number of a bar or rope equal to the index of a force?). This would require appropriate naming schemes, which would not be an artificial requirement)
- one could demand both points of a force being on the element to be replaced (artificial limitation, specific to Meclib) 

Implementation by:
- Maxima function `cleanUpByName()`
- Maxima function `cleanUpByParallel()`

These functions would reduce the force index lists in the names response.