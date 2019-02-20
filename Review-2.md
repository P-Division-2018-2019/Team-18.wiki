# CONCEPTUAL DESIGN
## Problem definition

### "Design a portable bar bending machine which should be capable of straightening a wire and bending the wire into the 3 desired [triangle(24 cm)___square(24 cm)___rectangle(8#4 cm#cm)] shapes and it has to take only one wire at a time to bend also it should have a capacity of bending the wires of diameters in the range of (2mm to 5mm).It should take the input from the user by a button and should indicate by sound after the completion of process using a buzzer.The cost of the machine should not exceed Rs.4000/- and the prototype should be completed in 11 weeks".


## Inputs and Outputs:

|Sl.no|Inputs|Outputs|
|-----|------|-------|
|1.|Electrical energy|Mechanical Energy|
|2.|Straight wire| Desired shaped wire|
|3.|User input|Notification|


#                                   Black box




![](https://user-images.githubusercontent.com/46956477/52909651-1fc3bd80-32b2-11e9-9500-ad3f68f6eb36.jpg)


## Functions of the system:

|Sl.no.|Functions|
|------|---------|
|1.|User-input|
|2.|Bending|
|3.|Indication|
|4.|Dispensing|

# Functional tree
![](https://user-images.githubusercontent.com/46956477/52909697-d0ca5800-32b2-11e9-9b1a-cb6fc41923d9.png)







#                               Glass Box



![](https://user-images.githubusercontent.com/46956477/52909677-74ffcf00-32b2-11e9-8ab8-ce5e4f24b47c.jpg)

## Morphological chart

|Sl.no|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|-----|--------|------|------|------|------|
|1.|User-input|IR Remote|Buttons|Voice recognition|Bluetooth|
|2.|Holding|Cargo bar holder|Grasper|Vice|Wooden plank|
|3.|Feeding|Stepper motor|Conveyor belt drive|Rollers||
|4.|Bending|Solenoid pin|Gear system|Pneumatic bender|Conduit Bender|
|5.|Sensing|IR sensor|Laser|Position sensor||
|6.|Notification|Buzzer|Vibration|LED|SMS|
|7.|Dispensing|Roll slider|Conveyor belt drives|Mechanical push|Container|


## Concept design

### Design-1
|Functions|Means|
|---------|-----|
|User-input|2|
|Holding|2|
|Feeding|1|
|Bending|2|
|Sensing|1|
|Notification|3|
|Dispensing|3|



![](https://user-images.githubusercontent.com/46956493/53066512-365a5680-34f6-11e9-8746-7aef3af66231.jpg)












### Design-2
|Functions|Means|
|---------|-----|
|User-input|3|
|Holding|1|
|Feeding|3|
|Bending|3|
|Sensing|3|
|Notification|1|
|Dispensing|2|

![](https://user-images.githubusercontent.com/46956477/52911958-be5f1700-32d0-11e9-9c1f-419221c8e232.jpg)

### Design-3
|Functions|Means|
|---------|-----|
|User-input|1|
|Holding|3|
|Feeding|4|
|Bending|3|
|Sensing|1|
|Notification|2|
|Dispensing|1|


![](https://user-images.githubusercontent.com/46956493/52912531-8eb40d00-32d8-11e9-9240-0eb236e983d6.jpg)




### Design-4
|Functions|Means|
|---------|-----|
|User-input|4|
|Holding|4|
|Feeding|3|
|Bending|1|
|Sensing|2|
|Notification|4|
|Dispensing|3|

![](https://user-images.githubusercontent.com/46956493/52912755-c2dcfd00-32db-11e9-8b63-6f5d4a50a916.jpg)