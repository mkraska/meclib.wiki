## Question variables

```
M: matrix( [a], [b], [c] );
```

## HTML template for question text
```
<table border="0">
 <tbody>
  <tr>
   <td>\( \left[ \begin{array}{c} a \\ b \\ c \end{array} \right] = \) </td>
   <td>[[input:S_M]]</td>
   <td>\(\, optional unit\)</td>
  </tr>
 </tbody>
</table>
<p>[[validation:S_M]] [[feedback:M]]</p>
```