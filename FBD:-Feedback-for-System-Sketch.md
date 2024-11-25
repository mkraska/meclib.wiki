We create PRTs for
- General properties of the sketch 
- Each support

### Question Variables

- Create indices for the relevant objects (number of the object in the list)
- Define list of objects for the system check
   - `sys` objects which must not be deactivated (which represent the structure and aren't replaced by reactions or resultants)
   - `env` objects which must be deactivated (supports, distributed loads)
- Include the Meclib macros for feedback functions

Insert this wherever convenient in the question variables:

```
stack_include("https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_fbd.mac" );
stack_include("https://raw.githubusercontent.com/mkraska/meclib/main/Maxima/fb_value.mac");

i_A: 2; i_B: 7; i_P: 4; i_q: 9; i_beam: 3;
sys: [i_beam]; env: [i_A, i_B, i_q];
```

### Question Text

Add feedback specifiers for each support, distributed load and the general system check

```
<p>[[feedback:fb_A]]</p>
<p>[[feedback:fb_B]]</p>
<p>[[feedback:fb_q]]</p>
<p>[[feedback:System]]</p>
```

Verify the question text and update the form. You may want to insert 1 in the fields for Sans and Tans of the PRTs, so that you can save the question before fully specifying the PRTs.

Set all PRT feedback styles to "Compact". This get's us rid of texts like "Well done". Check marks are sufficient.
Set all node feedback texts to HTML format. This ensures yellow background of the feedback.


### PRT `fb_A`

The [["bar"]] at support A is to be replaced by a force with index 1 in it's name because it replaces bar 1. Other names might be acceptable (e.g. A), but that would require a different name checking logic.

#### Feedback variables 

```
obj: stackjson_parse(objects);
[text, isOK]: fb_bar(obj, names, i_A);
[ntext, nOK]: fb_bar_name(obj, names, i_A);
```


