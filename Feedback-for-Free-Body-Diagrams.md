[[FBD Generic Validation Feedback]]



### Activation/Deactivation 

`names[n]="show"` is true if element with index n is activated and false if not.

This can be used to check if all supports or distributed loads are de-activated.

### Attached Forces and Moments

if a de-activated element has active forces or moments nearby, a list of indices is returned in the `names` list

### Helper functions and feedback for specific objects

These functions are included in [fb_fbd.mac]("https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_fbd.mac").

Include these functions in the question variables 

    stack_include("https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_fbd.mac");

- [[angle()]] angle between two directional objects
- [[direction()]] Identify the direction of objects, e.g. for parallelity check
- [[moment_of_force()]] Moment of a [["force"]] object about a given point
- [[parallelp()]] Check if two directional objects are parallel


- [[Feedback for "fix1"]]
- [[Feedback for "fix12"]]
- [[Feedback for "fix123"]]
- [[Feedback for "fix13"]]
- [[Feedback for unidirectional supports]] 
- [[Feedback for line loads]] 
