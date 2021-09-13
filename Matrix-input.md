## Question variables

```
M: matrix( [a, b], [c, d] );
```

## HTML template for question text
```
<table border="0">
 <tbody>
  <tr>
   <td>\( \left[ \begin{array}{c} a & b \\ c & d \end{array} \right] = \) </td>
   <td>[[input:S_M]]</td>
   <td>\(\, optional unit\)</td>
   <td>[[validation:S_M]]</td>
  </tr>
 </tbody>
</table>
<p>[[feedback:M]]</p>
```

[[Matrix Feedback]]