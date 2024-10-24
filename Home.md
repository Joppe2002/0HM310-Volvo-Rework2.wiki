![image](https://github.com/user-attachments/assets/fa070154-263a-4ffa-898c-191f7c4df754)

The goal of the simulation is to asses the effect of assertiveness of an autonomous vehicle (AV) on how a driving scenario is experienced by other road users. As part of human centered design, feedback from the simulation could be used to optimize the overtaking process by tweaking the AV algorithm. On the one hand a very assertive AV might be the best solution in a technical sense - to optimize traffic flow for example - but on the other hand, design for humans will not allow this as this could be an unpleasant experience. Furthermore, the simulation can be used to spark the discussion on the ethics of an AV briefly exceeding the legal speed limit to perform an overtake manoeuvre as this is part of the scenario. Humans often see the speed limit as a suggestion instead of a hard constraint. Incorporating this in the AV algorithm could positively influence traffic flow.  

**Driving Scenario**

A driving scenario is set up in which three vehicles drive on a two-lane road (figure at the top of the page). Initially, the truck and AV drive at a constant speed of ca. 30 km/h at a fixed distance from each other. As vehicle C approaches with 50 km/h, the AV will initiate a lane-switch at a certain distance between A and B, whilst also increasing speed and overtaking the truck. The simulation is performed for two different 'initiation' distances between A and B. Vehicle B will be the perspective of the experience user.

![image](https://github.com/user-attachments/assets/cf873da9-6293-4804-b9ac-ed7b90d79997)

Vehicle B will be driven by the experience user and therefore also be the perspective of the user. The perspective is in in first-person view.

![image](https://github.com/user-attachments/assets/77e7f2a6-008f-46cd-8a9d-238eac8b7f96)

**Required Feedback**

A data logger is implemented that logs the distance between vehicle A and B as well as the throttle-key input. This is done to relate if the user feels it is necessary to release the throttle based on the distance between vehicles A and B, which is a form of an evaluation metric.

![image](https://github.com/user-attachments/assets/84bcd188-8265-4a16-b7fd-cf669d5b321c)

Also once the manoeuvre is completed and the AV is in front of the truck, the simulation ends and the experiencer is asked to rate the driving scenario based on whether he/she had any issues with the AV and whether he found the manoeuvre appropriate and well executed. 

![image](https://github.com/user-attachments/assets/2033badc-4986-4487-81a0-34a03324bfe6)

**User Manual**

The simulation starts by pressing the "Start" (triangle) button located at the top center of the simulation screen in Unity. Pressing the 'C' key switches the point of view (POV) from third-person to first-person. The Volvo is controlled using the arrow keys: the up arrow accelerates, the down arrow decelerates or reverses, and the left and right arrows steer the vehicle left and right, respectively.