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
|  |Multi-diameter|4|Design 1 can |
|2.|Multiple-shapes|9|Conduit bender can bend the wire in multiple shapes as we can set the desired angles|
|  |Portable|-7|It consist of a hard circular solid table and also conveyor belt are used , so it is difficult to carry|
|  |Solo-wire bending|0|Both bend only one wire at a time|
|  |Multi-diameter|0|As compared to this datum,it can bend wires of multi-diameters |
|3.|Multiple-shapes|Datum||
|  |Portable|Datum||
|  |Solo-wire bending|Datum||
|  |Multi-diameter|Datum||
|4.|Multiple-shapes|9|Solenoid pin can bend the wire into multiple shapes as compared to design 3|
|  |Portable|-14|Size of this design is more compared to datum|
|  |Solo-wire bending|0|Both the prototype are solo wire bending machines|
|  |Multi-diameter|0|This machine can bend wires of multi-diameters compared to datum |
	
## Selection of design
### According to the PUGH chart,design 1 scores the highest and is the best among the four designs.So,design-1 is selected	
		
![](https://user-images.githubusercontent.com/46956493/53066512-365a5680-34f6-11e9-8746-7aef3af66231.jpg)















## Clustering of the systems :

![](https://user-images.githubusercontent.com/46956477/53154286-71d14f80-35e0-11e9-8880-1da3b6d75b3b.jpg)








### Subsytems identified:

   **1.Input unit**

   **2.Mechanism unit**

   **3.Output unit**

### Component hierarchy

![](https://user-images.githubusercontent.com/46956477/53155417-076dde80-35e3-11e9-99c9-0ec891c12af8.jpg)

## Interactions between subsystems
**Sub system 1** : **INPUT UNIT**

|-|Sub System 2|Sub System 3|
|-|------------|------------|
|Energy interaction|No|No|
|Data interaction|Yes|No|
|Material interaction|No|No|
|Spatial interaction|Yes|No|

**Justification**:

**Input Unit->Mechanism Unit(Data):** Input Unit sends a signal to Mechanism Unit to initiate the bending process by taking a desired shape as input from the user.

**Sub system 2** : **MECHANISM UNIT**


|-|Sub System 1|Sub System 3|
|-|------------|------------|
|Energy interaction|No|No|
|Data interaction|Yes|Yes|
|Material interaction|No|Yes|
|Spatial interaction|Yes|No|

**Justification**:

**Mechanism Unit->Input Unit(Data):** Mechanism Unit takes the command from the Input Unit to initiate the bending process by taking a desired shape as input from the user.

**Mechanism Unit->Output Unit(Data):** Mechanism Unit sends a signal as soon as the wire is bent in desired shape, so that the IR sensor detects the final product and hence LED light is glown to indicate the completion of the process. 

**Mechanism Unit->Output Unit(Material):** Mechanism Unit sends the bent wire to the Storing Unit where it dispenses it in a storage box.


**Sub system 3**  **OUTPUT UNIT**


|-|Sub System 1|Sub System 2|
|-|------------|------------|
|Energy interaction|No|No|
|Data interaction|No|Yes|
|Material interaction|No|Yes|
|Spatial interaction|No|No|

**Justification**:

**Output Unit->Mechanism Unit(Data):** Storing Unit receives the signal from the Mechanism Unit after the bending process due to which IR sensor senses the final bent wire and indicates the user by glowing a LED light.


**Output Unit->Mechanism Unit(Material):** Storing Unit receives the final bent wire from the Mechanism Unit and dispenses it in a storage box.












