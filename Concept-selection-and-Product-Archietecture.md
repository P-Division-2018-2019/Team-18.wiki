## Identified and prioritised objectives:
**1.Multiple-shapes.**
 
**2.Portable.**
 
**3.Solo-wire bending.**

**4.Multi-diameter.**

## Weightage for the Objectives:

|SL.NO|OBJECTIVES|WEIGHTAGE|
|-----|----------|---------|
|1.|Multiple-shapes|9| 
|2.|Portable|7|
|3.|Solo-wire bending|6|
|4.|Multi-diameter|4|

## PUGH CHART:

|SL.NO|OBJECTIVES|WEIGHTAGE|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4|
|-----|----------|---------|-------------|-------------|-------------|-------------|
|1.|Multiple-shapes|9|+|+|Datum|+|
|2.|Portable|7|+|-|Datum|--|
|3.|Solo-wire bending|6|0|0|Datum|0|
|4.|Multi-diameter|4|+|0|Datum|0|
|5.|+ Score||20|9|Datum|9|					
|6.|- Score||0|7|Datum|14|					
|7.|Total||20|2|Datum|-5|	
				
**The best concept selected is: Design 1**

## JUSTIFICATION:



|Design.No|Objectives|Score Given|Justification|
|---------|----------|-----------|-------------|
|1.|Multiple-shapes|9|It can bend the wire in multiple shapes as gear system can bend it in desired 3 shapes given by the user|
|  |Portable|7|The machine is more portable compared to the design 3, as conveyor belt is not used|
|  |Solo-wire bending|0|Both the design takes a single wire to bend at a time|
|  |Multi-diameter|4|Design 1 can bend the wire of diameters in the range of 2mm - 5mm |
|2.|Multiple-shapes|9|Conduit bender can bend the wire in multiple shapes as we can set the desired angles|
|  |Portable|-7|It consist of a hard circular solid table and also conveyor belt are used , so it is difficult to carry|
|  |Solo-wire bending|0|Both the design takes a single wire to bend at a time|
|  |Multi-diameter|0|There is no arrangement to set the size of wire to be bent in both the designs.|
|3.|Multiple-shapes|Datum||
|  |Portable|Datum||
|  |Solo-wire bending|Datum||
|  |Multi-diameter|Datum||
|4.|Multiple-shapes|9|Solenoid pin can bend the wire into multiple shapes as compared to design 3|
|  |Portable|-14|Size of this design is more and heavy components are used compared to Design 3|
|  |Solo-wire bending|0|Both the design takes a single wire to bend at a time|
|  |Multi-diameter|0|both the designs dont have any arrangement to set the size of wire  |
	
## Selection of design
### According to the PUGH chart,design 1 scores the highest and is the best among the four designs.So,design-1 is selected	
		
![](https://user-images.githubusercontent.com/46956493/53066512-365a5680-34f6-11e9-8746-7aef3af66231.jpg)















## Clustering of the systems :

![](https://user-images.githubusercontent.com/46956477/54126798-637f9200-442e-11e9-93dd-0280717d2cc9.jpg)



## Component hierarchy : 

![](https://user-images.githubusercontent.com/46956477/54343086-04a35e00-4664-11e9-8b0f-fc28f864d6d3.png)







### Subsytems identified:

   **1.Feeding unit**

   **2.Bending unit**




## Interactions between subsystems
**Sub system 1** : **FEEDING UNIT**

|-|Bending Unit|
|-|------------|
|Energy interaction|No|
|Data interaction|Yes|
|Material interaction|Yes|
|Spatial interaction|Yes|

**Justification**:

**Feeding Unit->Bending Unit(Data):**Feeding Unit sends a signal to Bending Unit so that after some delay during which the wire is being fed by the rollers, the steppar motor runs and the wire is been bent after regular intervals of further  delay.

**Feeding Unit->Bending Unit(material):** Feeding unit is 

**Sub system 2** : **BENDING UNIT**


|-|Feeding Unit|
|-|------------|
|Energy interaction|No|
|Data interaction|Yes|
|Material interaction|Yes|
|Spatial interaction|Yes|

**Justification**:

**Mechanism Unit->Input Unit(Data):** Mechanism Unit takes the command from the Input Unit to initiate the bending process by taking a desired shape as input from the user.

**Mechanism Unit->Output Unit(Data):** Mechanism Unit sends a signal as soon as the wire is bent in desired shape, so that the IR sensor detects the final product and hence LED light is glown to indicate the completion of the process. 

**Mechanism Unit->Output Unit(Material):** Mechanism Unit sends the bent wire to the Storing Unit where it dispenses it in a storage box.














