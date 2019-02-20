

## Problem Definition 

design a device which should pick the block and should move a certain distance and should place the blocks normally  and should orient the blocks in proper position based on color of the blocks. after completion of building castle the machine should automatically stop and indicate the user. the machine should be affordable. it should build a castle about 12 inches. The machine should be movable and the arm should move around 120 degrees and the claws of the machine should have minimum 2 degree of freedom

## Inputs and outputs of the system and black box model are represented below:
|inputs|outputs|
|-|-|
|1.Electrical energy | mechanical energy|
|2.pattern or dimensions of castle |build the desired model of castle having given dimensions.|
|3.Blocks |castle| 

## black box representation

![black box ss](https://user-images.githubusercontent.com/47059836/53002310-71a34980-3452-11e9-813d-83f43c66b752.png)





# function of the castle making machine

##### 1.picking the blocks
##### 2.place the blocks.
##### 3.orient the place blocks in correct position.
##### 4.stop and indicate that the work is done.
## Function tree

![function tree sssssss](https://user-images.githubusercontent.com/47059836/53079930-8862a280-351d-11e9-9a02-e7f65c40e962.png)


## Glass box representation

![glass box ssssssssss](https://user-images.githubusercontent.com/47059836/53081786-8864a180-3521-11e9-9d16-27f50bd15816.png)



## glass box representation in terms of functional blocks.






|function|sub function 1|sub function 2|
|-|-|-|
|function 1 ( pick the blocks)|  going to blocks |Grab the blocks|
|function 2 ( place of blocks)| move to desired distance|place it normally|
|function 3 ( orient the blocks)|check the colour  |arrange the blocks based on colour pattern|
|function 4 ( stop and indicate)|check the final arrangement of blocks|stop and indicate|

## Morphological chart:
|function | mean 1|mean 2|mean 3 |mean 4|
|-|-|-|-|-|
|1.   pick the blocks |   grabbler  |     claws |  vacuum pressure |talon |
|2.    place of blocks |      grabbler  |  claws      | vacuum pressure  | talon   |
|3.  orient the blocks |  IR sensors | colour sensor(TCS230) | colour sensors(TCS3200) | arduino  |
|4.   stop and indicate  |    stop grabbler movement |  alarms     | flash lights|   beep sound|   

## Design 1





![img_20190219_131326](https://user-images.githubusercontent.com/47059836/52998886-5e8c7b80-344a-11e9-9b55-62696502960a.jpg)




## design 2


![img_20190219_131342](https://user-images.githubusercontent.com/47059836/52998620-b8d90c80-3449-11e9-95d4-047d299e721c.jpg)


## design 3


![img_20190219_131315](https://user-images.githubusercontent.com/47059836/52998521-816a6000-3449-11e9-90df-6ad0450330d7.jpg)
























































