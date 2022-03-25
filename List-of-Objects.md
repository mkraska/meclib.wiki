"Switchable" means that the object can be activated or deactivated by double-click.

"Movable" means that the object or it's control points can be dragged around with the mouse.


| Object          | Interactivity | Return value in `names` |
|--------         |--------       |---------          |
| [["angle"]], [["angle1"]], [["angle2"]]  | | label string |
| [["bar"]]       | Switchable    | "show" or list of load indices if hidden         |
| [["beam"]]      | Switchable    | state             |
| [["circle"]]    | Switchable    | state             |
| [["circle2p"]]  | Movable       | [x1,y1],[x2,y2]   |
| [["crosshair"]] | Movable       | 0                 |
| [["dashpot"]]   | Switchable    | "show" or list of load indices if hidden             |
| [["dim"]]       |               | label string      |
| [["dir"]]       |               | label string      |
| [["disp"]]      |               | label string      |
| [["fix1"]], [["fix12"]], [["fix123"]], [["fix13"]] | Switchable | "show" or list of load indices if hidden  |
| [["force"]]     | Movable       | expression        |
| [["forceGen"]]  | Generator     | 0                 | 
| [["grid"]]      |               | 0                 |
| [["label"]]     |               | 0                 |
| [["line"]]      |               | 0                 |
| [["line2p"]]    | Movable       | [x1,y1],[x2,y2]   |
| [["mass"]]      |               | 0                 |
| [["moment"]]    | Movable       | expression        |
| [["momentGen"]] | Generator     | 0                 | 
| [["node"]]      |               | label string      |
| [["point"]]     |               | label string      |
| [["polygon"]]   | Switchable    | state             |
| [["q"]]         | Switchable    | "show" or list of load indices if hidden |
| [["rope"]]      | Switchable    | "show" or list of load indices if hidden             |
| [["rot"]]       |               | label string      |
| [["spline"]]    | Movable       | expression f(x)   |
| [["springc"]]   | Switchable    | "show" or list of load indices if hidden             |
| [["springt"]]   | Switchable    | "show" or list of load indices if hidden              |
| [["wall"]]      | Switchable    | "show" or list of load indices if hidden              |

