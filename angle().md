returns the angle between two directional objects in radians.

Helper function for [[Feedback for Free Body Diagrams]]

Requires [[direction()]].

```
angle(a,b):= block([da,db],
    da: direction(a), db: direction(b),
    if listp(da) and listp(db) then 
        return(-carg(da[1]+%i*da[2])+carg(db[1]+%i*db[2]) ) 
);
```