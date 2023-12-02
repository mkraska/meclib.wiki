Subtopic of [[Moving objects by scripts]]

Basic Elements of Meclib scripting

- Create control points
- Assign callbacks for dragging
- Bind control points as sliders to lines or circles
- Create animation sequences  
- Create groups for simultaneous movement of objects

### Create control points

- Create new points at the location of some object points and move the objects by callback of the control point
- Convert an object point to a control point
  ```
  var st = objects[20];
  st.p1.setAttribute({fixed:false, visible:true, name:""})
  st.p2.setAttribute({fixed:false, visible:true, name:""})
  ```
  


