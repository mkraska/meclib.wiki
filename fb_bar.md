To be implemented

### `[txt, isOK]: fb_bar(o, n, i, description, flags)`

- `txt` feedback text
- `isOK` flag for test result
- `o` list of objects
- `n` names field
- `i` index of `bar` object
- `description` string with Text to identify the object for the user
- `flags` optional string with further instructions
  - `T` means accept tensile forces only.
  - `2` means test for antiparallel forces close to both ends.

[Source](https://github.com/mkraska/meclib/blob/main/Maxima/fb_fbd.mac)

This function provides feedback on [["force"]] reactions replacing a [["bar"]] object in the framework of [[Feedback for Free Body Diagrams]].

Checks done by the `fb_bar()`:

- Is the object deactivated?
- Single reaction: (no `2` option)
  - Is there a single reaction force with matching name index? Index of the name must match the label of the bar, usually a number. 
  - Is the force parallel to the bar?
  - if `T` option is set: Is the force defined as a tensile force?
- Antiparallel reaction: (`2` option)
  - Are there exactly two reactions with matching name index? Index of the name must match the label of the bar, usually a number. 
  - Are the reactions parallel to the bar?
  - if `T` option is set: Are the reactions defined as a tensile force?


### Typical PRT

**Feedback variables:**

```
obj: stackjson_parse(objects);
[text, isOK]: fb_bar(obj, names, i1, "Stab 1: ", "T");

```
**PRT node 1** test for correct direction

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.

