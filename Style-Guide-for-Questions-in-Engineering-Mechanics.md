This guide summarizes conventions to be respected in STACK questions for Engineering Mechanics at THB.

## Naming of input and feedback nodes

The names of input and feedback nodes should be derived from the name of the model solution. 

Advantages:
- In case of insertion of a new input, the naming scheme is not spoiled as in number based 

Disadvantage: 
- You always have to rename the default input field and prt fields either by deleting them or by using the "Tidy question tool".

If the correct solution is stored in a variable `FA` then the standard field specification would be:

    [[input:S_FA]] [validation:S_FA]] [[feedback:FA]]

This creates the fields **Input: S_FA** and **PRT: FA**