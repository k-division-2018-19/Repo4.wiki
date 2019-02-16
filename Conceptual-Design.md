## Problem Definition 

Design a device which should build a castle with proper block handling ,should have certain lifting capacity and rugged in nature.Along with this it cost should not exceed Rs 4000/-,it should build minimum 10 inch castle,weight should not exceed 3 kg with minimum 2 hours working duration continuously.with several features like checking the orientation before placing the block,alert us when it lifts more than 50 grams of material,automatic and detect special blocks using IR sensors.

## Inputs and outputs of the system and black box model are represented below:
|inputs|outputs|
|-|-|
|1.Electrical energy | mechanical energy|
|2.pattern and blueprint of castle |build the desired model of castle|
|3.Blocks |castle| 

## black box representation




# function of the castle making machine
##### 1.accepting the code and work according to blueprint.
##### 2.sensing the shape and size of blocks and placing them in proper orientation.
##### 3.check the misplaced block if any, and place them properly.
##### 4.should automatically close its work after completing the castle.




## glass box representation in terms of functional blocks.






|function|sub function 1|sub function 2|
|-|-|-|
|function 1 ( code authentication)|   accept the code|validate the code|
|function 2 ( detection of blocks)|  check the blocks |place the blocks|
|function 3 ( detect the misplaced blocks)|correct misplaced blocks|place them properly|
|function 4 ( compare model with initial blueprint)|compare model |stop|

## Morphological chart:
|function | mean1|mean2|mean3|mean4|
|-|-|-|-|-|
|1.  code authentication   |    computer![](https://www.bing.com/images/search?view=detailV2&ccid=EmlszNIT&id=AF4E65DE16DF81AA5995C41D421C0473D1F8BFB5&thid=OIP.EmlszNITfRn7tWs8qigRswHaGH&mediaurl=https%3a%2f%2fusedcomputersforsale.files.wordpress.com%2f2014%2f02%2fused-desktop-computers.jpg&exph=846&expw=1024&q=computer+&simid=607991501712458038&selectedIndex=4)     |   arduino     |      
|2.  detection of blocks   |        IR sensor |   bar code     |   
|3.  detect the misplaced blocks   |      camera sensor   |    IR sensor    |  
|4.  compare model with initial blueprint   |    comparison through programming     |        |     





































