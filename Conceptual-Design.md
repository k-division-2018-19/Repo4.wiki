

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

![img_20190221_135645](https://user-images.githubusercontent.com/47136933/53154785-86621780-35e1-11e9-93d1-6f7a71588eb0.jpg)



## design 2
![img_20190221_135715](https://user-images.githubusercontent.com/47136933/53154888-c628ff00-35e1-11e9-96d8-2b387b633c0c.jpg)




## design 3


![img_20190221_135728](https://user-images.githubusercontent.com/47136933/53154951-f40e4380-35e1-11e9-883f-63cb7253bc73.jpg)


## design 4



![img_20190221_135752](https://user-images.githubusercontent.com/47136933/53155007-228c1e80-35e2-11e9-8aca-04293d3105df.jpg)






















































