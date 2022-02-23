### Input 

| Field | Value
|--|-- 
| Input type | Matrix
| Model answer | Matrix variable

### Potential response tree for symbolic answers

| Field | Value
|--|-- 
| Format | Compact
| Answer test | AlgEqiv
| SAns| `S_<name>`
| TAns | `<name>`

### Potential response tree for numeric answers

    toList(m):= args(transpose(m))[1];

| Field | Value
|--|-- 
| Format | Compact
| Answer test | NumRelative
| SAns| `toList(S_<name>)`
| TAns | `toList(<name>)`