### [OK, text]: fb_name(n, i, lon)

- `OK` boolean variable indicating pass of the test
- `text` feedback text in case that the test is not passed.
- `n` the meclib `names` list
- `i` index of the object, which is replaced by the reaction
- `lon` list of allowed names

```
fb_name(n,i,lon):=block([name,txt],
    name: none,
    if listp(n[i]) then
      if not emptyp(n[i]) then name: n[n[i][1]], 
    if member(name,lon) then return( ["",true]) else return([castext("\\({@name@} \\) ist kein passender Name für die Lagerreaktion."), false]) 
);
```