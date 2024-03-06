## Add Randomization

We want to create random triangles.

**Question variables**
- Replace the definitions of `aa` and `bb` with random numbers. In order to get reasonable triangles, randomly selected pairs of values are used.
```
[aa,bb]: rand([ [1,4], [1,3], [2,4], [2,3], [2,2], [3,3], [3,2], [3,1], [4,2], [4,1] ]); 
```

**Question note**

Randomized questions need a question note. It must be unique for each variant of the question but it may contain added information.

- Add `{@'a=aa@},{@'b=bb@}` to the Question note field.