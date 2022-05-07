[["q"]] is line load with constant or linearly varying (trapezoidal) distribution. It is replaced by one or two resultant forces. Two forces may be convenient, if a trapezoidal distribution is mentally split into a constant and a triangualar part.

Checks done by `fb_fix13()`:

- Is the object really of type [["q"]] (just for developers)?
- Is the object deactivated?
- Has meclib found any reactions by proximity check?
- Are more than two reactions?
- Are both reactions of type [["force"]]?
- Is the resultant force correct?
- If it is a single reaction, is the position correct?
- Is the resultant moment correct?

Example question: "FBD Tutorial Streckenlastresultierende (I)" at [abacus.aalto.fi/develop/4.4beta](https://abacus.aalto.fi/develop/4.4beta)

![image](https://user-images.githubusercontent.com/12987918/167019670-636f3960-8aa1-46a2-9976-998219746fa4.png)


### Typical PRT

**Feedback variables:**


```
obj: stackjson_parse(objects);
[text, isOK]: fb_q(obj, names, i_fix13, "Streckenlast: ");
```

**PRT node 1** 

Algebraic test for `isOK = true` and feedback of `{@text@}` for both branches.


### [txt, isOK]: `fb_q(o, n, i, description)`

- `txt` feedback text
- `isOK` correctness flag
- `o` list of objects
- `n` names field
- `i` index of [["fix13"]] object
- `description` string with Text to identify the object for the user
- `q1` value at startpoint
- `q2` value at endpoint
- `le` grid unit length

```
fb_q(o, n, i, description, q1, q2, le):=block(
   
);
```

