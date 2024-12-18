`angle(o1,o2)` 

- `o1` directional object 1
- `o2` directional object 2

returns the angle between two directional objects in radians.

Helper function for [[Feedback for Free Body Diagrams]]

[Source](https://github.com/mkraska/meclib/blob/main/Maxima/fb_fbd.mac)

### Example

Let's say you want to check if a force object from some interactive input has the correct direction. 
In the question variables you define the system sketch with the movable object

    initdata: ...
    i_o: 3;

    tansdata: ...
    ti_o: 3;

This is what you do in the feedback variables:

    obj: stackjson_parse(objects);
    a: angle(obj[i_o, tansdata[ti_o]);

In the answer test you do a numeric comparison (NumAbsolute) with SAns `a` and TAns `0`

True feedback: 

    The object has the correct direction.

False feedback:

    The direction of the object is not correct. The angle is off by {@dispdp(a*180/pi,1)@}°.

