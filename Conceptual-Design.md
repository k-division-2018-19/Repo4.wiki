## Problem Definition 

Design a device which should build a castle with proper block handling ,should have certain lifting capacity and rugged in nature.Along with this it cost should not exceed Rs 4000/-,it should build minimum 10 inch castle,weight should not exceed 3 kg with minimum 2 hours working duration continuously.with several features like checking the orientation before placing the block,alert us when it lifts more than 50 grams of material,automatic and detect special blocks using IR sensors.

## Inputs and outputs of the system and black box model are represented below:
|inputs|outputs|
|-|-|
|1.Electrical energy | mechanical energy|
|2.pattern or dimensions of castle |build the desired model of castle having given dimensions.|
|3.Blocks |castle| 

## black box representation

![black box screen](https://user-images.githubusercontent.com/47059836/52967738-f9487400-33d0-11e9-9a11-5d0f8d1810bd.png)





# function of the castle making machine

##### 1.sensing the shape and size of blocks and placing them in proper orientation.
##### 2.alert us when it lifts 50 grams of materials.
##### 3.should automatically close its work and sense special blocks using IR sensors.
## Function tree

![tree ss](https://user-images.githubusercontent.com/47059836/52971285-e8056480-33dc-11e9-8f35-f8ccb765076a.png)




## Glass box representation

![sub function ss](https://user-images.githubusercontent.com/47059836/52971039-fc952d00-33db-11e9-9879-18d4de1e8547.png)



## glass box representation in terms of functional blocks.






|function|sub function 1|sub function 2|
|-|-|-|
|function 1 ( code authentication)|   accept the code|validate the code|
|function 2 ( detection of blocks)|  check the blocks |place the blocks|
|function 3 ( detect of weight)|check the weight of block |blow alarm when weight exceeds 50g|
|function 4 ( compare model with required design)|compare model |stop|

## Morphological chart:
|function | mean 1|mean 2|mean 3 |mean 4|
|-|-|-|-|-|
|1.  code authentication   |   password  |     O.T.P |    bio-metric methods  |  via S.M.S  |
|2.  detection of blocks   |        IR sensors |   bar code     | image sensors   |  Block coding technique  |
|3.  detection of weight  |  Gravimetric methods | postal scales  | weight sensors  | measuring by density  |
|4.  compare model with required design  |    comparison through programming     |  image sensors      | dimensions comparison| shape and size comparison  |   

## Design 1





![img_20190219_131326](https://user-images.githubusercontent.com/47059836/52998886-5e8c7b80-344a-11e9-9b55-62696502960a.jpg)




## design 2


![img_20190219_131342](https://user-images.githubusercontent.com/47059836/52998620-b8d90c80-3449-11e9-95d4-047d299e721c.jpg)


## design 3


![img_20190219_131315](https://user-images.githubusercontent.com/47059836/52998521-816a6000-3449-11e9-90df-6ad0450330d7.jpg)
























