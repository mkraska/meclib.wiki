Interactivity legend:

- "Switch": object can be activated or deactivated by double-click.
- "Move": object or it's control points can be dragged around with the mouse.
- "Delete": object can be deleted by double-click (if active)
- "Generate": object can generate [["force"]] or [["moment"]] objects by dragging sample objects with the mouse.

Return value: only relevant for interactive input


| Object          | Interactivity | Return value in `names` | Example |
|--------         |--------       |---------          |--- |
| [["angle"]], [["angle1"]], [["angle2"]]  | | label string |![image](https://user-images.githubusercontent.com/12987918/184476430-38b6119e-d1e0-4cf7-aa9e-4e9952f03d5e.png) |
| [["axes"]]       |          |                 |  | 
| [["bar"]]       | Switch    | "show" or list of load indices if hidden         | ![image](https://user-images.githubusercontent.com/12987918/184477059-63951867-2359-4849-903b-c8492788192b.png) | 
| [["beam"]]      | Switch    | state             |![image](https://user-images.githubusercontent.com/12987918/184477264-719e9b01-6749-4123-8176-53abd09c7d45.png)  | 
| [["circle"]]    | Switch    | state             |![image](https://user-images.githubusercontent.com/12987918/184477427-32475f6f-e3d5-4269-8623-87b070564de5.png) | 
| [["circle2p"]]  | Move       | [x1,y1],[x2,y2]   |![image](https://user-images.githubusercontent.com/12987918/184477583-c8858ebd-bc3c-44d9-8ed2-97d631fe7cb7.png) | 
| [["crosshair"]] | Move       | 0                 |![image](https://user-images.githubusercontent.com/12987918/184477926-638fc2ef-2a15-480e-8d02-5dc51fdc1636.png) | 
| [["dashpot"]]   | Switch   | "show" or list of load indices if hidden             |![image](https://user-images.githubusercontent.com/12987918/184478102-4e29d6e1-dca1-49f7-800a-dfae3e1e7620.png) | 
| [["dim"]]       |               | label string      | ![image](https://user-images.githubusercontent.com/12987918/184478346-ca3dec38-464c-4ca2-b7d3-3cf05d0d8119.png)| 
| [["dir"]]       |               | label string      | ![image](https://user-images.githubusercontent.com/12987918/184478541-0e50c01b-0076-4da1-9cf5-82ae09b37070.png)| 
| [["disp"]]      |               | label string      |![image](https://user-images.githubusercontent.com/12987918/184478582-00d7303b-92bf-44d6-946a-a8a4cac4789f.png) | 
| [["fix1"]], [["fix12"]], [["fix123"]], [["fix13"]] | Switch | "show" or list of load indices if hidden  |![image](https://user-images.githubusercontent.com/12987918/184478810-e249bae2-61f2-4268-96fe-98455b9602d0.png) | 
| [["force"]]     | Move, delete       | expression        | | 
| [["forceGen"]]  | Generate    | 0                 |  | 
| [["grid"]]      |               | 0                 | | 
| [["label"]]     |               | 0                 | | 
| [["line"]]      |               | 0                 | | 
| [["line2p"]]    | Move    | [x1,y1],[x2,y2]   | | 
| [["mass"]]      |               | 0                 | | 
| [["moment"]]    | Move, delete      | expression        | | 
| [["momentGen"]] | Generate    | 0                 |  | 
| [["node"]]      |               | label string      | | 
| [["point"]]     |               | label string      | | 
| [["polygon"]]   | Switch    | state             | | 
| [["q"]]         | Switch    | "show" or list of load indices if hidden | | 
| [["rope"]]      | Switch    | "show" or list of load indices if hidden             | | 
| [["rot"]]       |               | label string      | | 
| [["spline"]]    | Move       | expression f(x)   | | 
| [["springc"]]   | Switch   | "show" or list of load indices if hidden             | | 
| [["springt"]]   | Switch    | "show" or list of load indices if hidden              | | 
| [["wall"]]      | Switch    | "show" or list of load indices if hidden              | | 

