How do we detect which force or moment matches what support or connection?

In Meclib, a proximity check is made for active forces (start and end point) and active moments (center point).

For isolated supports, this is sufficient for matchmaking.

Ambiguities arise in the case that multiple supports apply to a single point, e.g. the nodes of a truss or multiple ropes or bars.

The ambiguity can be reduced by 

- checking for parallelity condition (this won't help in a truss with parallel bars at the same node)
- name checking (is the name of the support part of the reaction name? Is the number of a bar or rope equal to the index of a force?). This would require appropriate naming schemes, which would not be an artificial requirement)
- one could demand both points of a force being on the element to be replaced (artificial limitation, specific to Meclib) 

Implementation by:
- Maxima function `matchByName()`
- Maxima function `matchByParallel()`

These functions would reduce the force index lists in the names response.

### `matchByParallel()`

Takes the objects and names list and returns a reduced names list. The list is reduced such that indices are removed for loads which are not parallel to the item they replace. Loads of items, where parallelity can't be established, are kept.

```
matchByParallel(o,n):=block([res, llist],res: [],
    /* for all objects */
    for i:1 thru length(o) do (
        /* if names entry is not a list, copy it to result */
        if (not listp(n[i])) then res: endcons(n[i], res) else (
            /* either a nondirectional item or parallel to the force */
            display(i, n[i]),
            llist: sublist(n[i], 
                lambda([x], 
                    member(o[i][1], [ "fix12, fix123", "circle", "rope" ]) or
                    parallelp(o[i], o[x] )
                )
            ),
            res: endcons(llist, res)
        )
    ),
    return(res)
);
```