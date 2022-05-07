### `parallelp(obj1, obj2)`

returns `true` if two objects are parallel or `false` otherwise

This is a helper function for [[Feedback for Free Body Diagrams]].
Requires [[direction()]].

```
parallelp(a,b):= block([da,db],
    da: direction(a), db: direction(b),
    if listp(da) and listp(db) then 
        return(is (abs(da[1]*db[2]-da[2]*db[1])<0.05) )
);
```
