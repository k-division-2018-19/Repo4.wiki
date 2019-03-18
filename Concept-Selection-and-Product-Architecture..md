## weights assigned to prioritized.

|objectives| Weightage|
|-|-|
|1. build a castle |  9  |
|2.lifting capacity| 7|
|3. Movability| 2|
|4.automatic|4|
|5.proper handling of blocks|5|

## pugh chart

|objectives|weightage|design 1|design 2|design 3|design 4|
|-|-|-|-|-|-|
|1.build a castle|9| +|datum |++ |+ |
|2.lifting capacity|7|+|datum|++|0|
|3.movability|2|-|datum|0|--|
|4.automatic|4|0|datum|0|0|
|5.proper handling|5|+|datum|++|+|
|+ score|+77|+21|0|+42|+14|
|- score|-6|-2|0|0|-4|
|total|+71|19|0|42|-10|

the best concept selected is design 3.

## justifications

|design no.|objectives|score given|justification|
|-|-|-|-|
||build a castle |9|we can control claws speed through gears and build castle easily|
|1.|lifting capacity|7|base is strong and grabbler can lift blocks easily|
||movability|-2|not movable as it has fixed base.|
||automatic|0|works automatically same as datum|
||proper handling|+5|with linkage mechanism and grabbler it can handle blocks easily.|


|design no.|objectives|score given|justification|
|-|-|-|-|
||build a castle |datum|----|
||lifting capacity|datum|----|
|2.|movability|datum|----|
||automatic|datum|----|
||proper handling|datum|----|

|design no.|objectives|score given|justification|
|-|-|-|-|
| |build a castle|18|it has strong body with more stability.|
|3.|lifting capacity|14|claws are connected with body by strong shoulders and lift blocks easily. |
||movability|0|it has fixed base but handler and grabbler can  move freely. |
||automatic|0|same as datum|
||proper handling|10|  claws grab blocks properly and use of server motor enhance the handling. |


|design no.|objectives|score given|justification|
|-|-|-|-|
| |build a castle|9|build castle but building procedure is complex.|
||lifting capacity|0|same as datum  it can lift blocks  |
|4.|movability|-2|degree of freedom is less and movable in little extent.|
||automatic|0|same as datum|
||proper handling|5|wrist,joints and gripper can holds blocks firmly.|

#### Functional structure for automatic castle building robot looking at the user actions and system behaviour table.




![git](https://user-images.githubusercontent.com/47114600/53694763-6c8eb480-3dd9-11e9-9a20-1e52b32f1c26.png)












#### Identified subsystem list:

|Sl.no|Sub system name|
|-|-|
|1| machine movement system|
|2| grabbing and arranging system |
|3| controlling system |
|4| indication |

### Interaction details:

##### Material interactions: solids,liquids and gases that flow from one subsystem to next.

##### Energy interactions: energies that must be transmitted or shielded between sub systems.

##### Data interactions: signals(tactile,acoustic,electrical,visual,etc.)that must be processed from one system to the next.

##### Spatial interactions : geometrical dimensions,degrees of freedom,tolerances and constraints that must be maintained between the sub systems.

|| Subsystem 1|||
|-|-|-|-|
||Subsystem 2|Subsystem 3|Subsystem 4|
|Energy interaction| yes  |  no| no |
|Data interaction| no  | no |no  |
|Material interaction| yes | no | no |
|Spatial interaction|  yes| no |no  |

##### Explaination:
subsystem 1 interacting with subsystem 2 through mechanical energy interaction as block has to move to desired distance in order to pick it.There is material interaction of solid blocks. There is a spatial interaction  as Geometrical dimensions of blocks and degree of freedom of machines must be maintained between sub system 1 and 2 so that machine perform well.






|| Subsystem 2|||
|-|-|-|-|
||Subsystem 1|Subsystem 3|Subsystem 4|
|Energy interaction| yes |  no| no |
|Data interaction|  no | yes  |  no|
|Material interaction| yes |no  |  no|
|Spatial interaction| yes |  yes|  no|

##### Explaination:
subsystem 2 interacting with subsystem 3 with data as signals are passed between them through IR sensors and color sensors in order to arrange the blocks in terms of color and checking the final arrangement. It is interacting spatially as blocks dimensions and color are neccessary in both arranging and checking. 





|| Subsystem 3|||
|-|-|-|-|
||Subsystem 1|Subsystem 2|Subsystem 4|
|Energy interaction| no | no |  yes|
|Data interaction|  no|  yes|  yes|
|Material interaction|no  |no  |  no|
|Spatial interaction|  no|  yes|  no|

##### Explaination:


subsystem 3 interacting with subsystem 4 through  electrical energy as this energy is necessary  for checking the blocks through sensors and indicating through beep sound or flash lights.They are interacting through data as after checking blocks machine send signal for indication of work completion.





|| Subsystem 4|||
|-|-|-|-|
||Subsystem 1|Subsystem 2|Subsystem 3|
|Energy interaction|no  | no |yes  |
|Data interaction|  no|  no|  yes|
|Material interaction|no  |no  | no |
|Spatial interaction|  no|  no|  no|

##### Explaination:

subsystem 4 interacting with subsystem 3 through  electrical energy as this energy is necessary  for checking the blocks through sensors and indicating through beep sound or flash lights.They are interacting through data as after checking blocks machine send signal for indication of work completion.



## component heirarchy
![hierarchy](https://user-images.githubusercontent.com/47059836/53749774-249d8980-3ece-11e9-9515-924e35c6f78f.png)

## selected design
Design 3
![img_20190221_135728](https://user-images.githubusercontent.com/47136933/53154951-f40e4380-35e1-11e9-883f-63cb7253bc73.jpg)









