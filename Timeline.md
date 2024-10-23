# Timeline of 0HM310 Project of Group 2 (Joppe, Mike, Zohra)

This wiki page documents the progress of the Societal Factors course project. Weekly updates highlight the advancements in applying theoretical concepts to the project and the development of its recreation in Unity.

## Week 1
The focus of the first week was on understanding the use-cases that were discussed during the lecture. Another task was downloading, installing and getting the Unity project running. 

## Week 2
Whilest figuring out how the project in Unity works, we also discussed potential and feasible use-cases among ourselves. The use-cases mentioned during the lectures (and covered in the textbook) are interstate driving, autonomous valet parking and full automation.
As a group we concluded that not one of the suggested use-case fully captured our interest. However, there were certain aspects, such as changing lanes and environmental awareness with regards of the other (vulnerable) road users that were interesting.
Keeping these aspects in mind along with our own experiences, the following scenarios were created:

1.  **Crossing a busy crosswalk**

Upon leaving the train station of Eindhoven and continuing toward the TU/e Campus, you're initially faced with a zebra crossing that is often very crowded. Cars and taxi's that drop people of at the train station have to also cross this zebra crossing. As a human driver, getting through this crosswalk can be challenging if you don’t take the initiative to advance. So as a 'human' driver you must maintain eye contact with pedestrians and try to 'approach' the pedestrians as comfortable as possible, otherwise you could remain stuck for hours.
As a human, you're able to judge when it's safe to make advances by observing pedestrians, for example (prematurely) cutting across the path of someone who is about to enter the crosswalk.
But in the case of an autonomous vehicle, how will the pedestrians react or respond to the vehicle that makes the same advances with the same (programmed) logic as a human, without a 'human' to interact with?

2. **Lane changing on the high way**

When driving in the right lane of the highway you're mostly likely met with a truck which by law must stay in the right lane unless overtaking or performing a specific maneuver. Trucks are also restricted to a maximum speed of 80 km/h. As a driver of a regular vehicle, you're allowed to drive up to 100 km/h, meaning at some point, you'll need to overtake the truck by changing to the left lane. 
Like in real life, in this scenario there's another vehicle already traveling in the left lane at a higher speed compared to yours because you've slowed down for the truck. 
The challenge lies in determining what consitutes a comfortable lane change where all involved parties are also safeguarded. 

Ultimately, the decision was made to proceed with scenario 2: "Lane changing on the highway." This choice was based on the potential for a broader project scope and the opportunity to investigate more theoretical concepts compared to scenario 1.

## Week 3
This week the scenario definition was finalized and uploaded to the Wiki's Hope Page. Additional aspects were considered for the scope of the project, such as valuating whether it is appropriate for an autonomous vehicle to briefly exceed the speed limit in the favour of overall safety. Another aspect was what is considered a 'comfortable' lane change, not only for the passengers inside the autonomous vehicle but also for the passengers in the other vehicle.

The implementation of the scenario in Unity proved to be quite challenging. The complexity of both the scenario and the Unity project in combination with the absence of the supervising teacher, resulted in a setback in the overall planning.
Due to the delays in implementing the project in Unity, the decision was made to divide tasks. One member will explore alternative methods for implementing the scenario in Unity, while another continues working with the existing project set up by the teacher.

## Week 4
This week the full focus was on the implementation of the scenario. The details and methods behind the scenario was thought out. Our desired autonomous vehicle (AV) behavior involves switching between lanes by navigating through two sets of waypoints. The decision-making process for lane changes will be based on the distances between surrounding vehicles. The vehicle's velocity can be adjusted by calculating the required speed based on the distance to be covered and the time available to complete the maneuver.
An alternative method was discovered by using Volvo's Unity template of their test track in Sweden. This template provided a new platform for the simulation of the scenario. As a result, more time was invested in understanding the simulatior's functionality and potential.
 
Work done in the teacher's Unity project was paused this week, as the team concetrated on trying to apply the needed logic/programming for the scenario in a blank Unity project. This also involved learning Unity from scratch by using YouTube tutorials and step by step advancing for example from 2D examples to 3D examples, with how to implement prefabs of other projects or  to adding 'standard dynamics' to a model. Through practice and debugging, the underlying workprinciples of Unity became much clearer. 

## Week 5
At the end of this week, on Friday, we had a guest lecture from Marieke Martens. She shared valuable insights and feedback on our project. Apparently she had written an article on one of the theoretical aspects we were exploring, whether it is appropiate for an autonomous vehicle to exceed the speed limit briefly in favour of the overall safety. This added depth to our approach, reassuring us that there is theoretical support for this concept.  

Furthermore, she mentioned to add some sort of testing method to evaluate passenger comfort. For example that someone that is seated in the AV can press a button to show uncomfort when the AV changes lanes. We had already considered investigating what constitutes a "comfortable" distance between vehicles on the highway but hadn’t fully explored the impact of acceleration. Specifically if we allow the AV to exceed the speed limit, we need to determine what is then still deemed comfortable for the passengers. Multiple sources (including our other course Smart Vehicle) has mentioned that an acceleration of max 1.1 m/s^2 is deemed comfortable enough for passengers in a car. 

In addition to the theoretical improvements, we made significant progress on the practical side of the project, the simulation of the scenario. In the Unity project provided by the teacher, we created an AV that follows waypoints, with the ability to stop and adjust speeds. We also began exploring methods to code or find a script that can automatically generate waypoints. We're investigating whether it's possible to use two sets of waypoints, allowing the AV to switch lanes at the press of a specific key.
Regarding the Volvo project, we successfully added waypoints, and the system now has a block that follows these waypoints. The same advancements as mentioned with the Unity project will be also looked into regarding the Volvo simulator. 

## Week 6
This week, we decided to fully focus on the Volvo project, as it proved to be more successful compared to implementing the scenario in the pre-designed environment provided by the teacher.

One major setback we encountered was the size of the Volvo project, which made it too large to push to GitHub, preventing other team members from accessing it. As a workaround, we decided to use OneDrive to store the project in the cloud. While this allows us to share the project, the drawback is that it can't be directly opened via the cloud, and we are still working on resolving that issue.

In the meantime, we continue to work on getting the autonomous vehicle to switch lanes between two sets of waypoints, both in the Volvo simulator and teacher's simulation environment.

## Week 7
We had a major breakthrough in making the Volvo project accesible. Joppe succesfully managed moved the project folders to a new GitHub repository, which made the project accessible to the rest of the team. This significantly accelerated the progress in recreating the scenario in Unity. 

In addition to the already-present Volvo, we added a Tesla to represents the AV, along with a truck that drives in the AV’s initial lane at a lower speed. 
We first tested the lane-changing method in a standalone environment, which proved to be succesful and was then implemented in the final scenario. The lane change is based on the AV's waypoint set, with introducing an x-axis offset to simulate a shift to the left lane.

Initially, lane changing was triggered by a button press, but this has now been changed to occur based on a threshold distance between the AV and the Volvo. This new trigger was successfully integrated, eliminating the need for a manual button press.

Another aspect we took into account was how safe the driver of the Volvo feels when the AV changes lanes. This was monitored by logging when the driver pressed a button. Additionally, we logged the time and the inter-vehicle distance to analyze potential reasons for the button press. This data is first stored in a text file, with further analysis performed in MATLAB.

For week 8, our focus is on refining certain areas. These include fine-tuning vehicle speeds, revising the button press method for safety logging, and applying a Bézier curve to the waypoints to create smoother vehicle movement. Additional tasks include implementing a turn signal for the Tesla, adding a collision box to the truck, and creating a user manual.

## Week 8
This week, we successfully refined several areas of the project. The speed fine-tuning for the vehicles was completed, but the Volvo cannot reach the desired 50 km/h. It currently shows 47 km/h on the screen, which is due to how Unity calculates hard-coded values into "real" speeds. After consulting with a TA, we learned that reverse-engineering the exact value required to hit 50 km/h is complex because Unity has different measurements (and thus not meters or centimeters).
Additionally, the button press method for safety logging has been improved. Instead of using an instant press, the method now involves holding a button, where releasing it when danger is perceived triggers a "unsafe feeling". The 'L' key has been swapped with the 'up arrow' key, which is also used for acceleration. As a result, when the Volvo driver feels anxious and releases the accelerator (i.e., the up arrow key), this moment is logged as a potential safety concern.
Efforts to implement Bezier curves to adjust the car's direction proved more challenging than expected. The changes had minimal impact, so this feature was ultimately omitted.
A collision box was successfully added to the truck's tires to prevent the autonomous vehicle (AV) or Volvo from colliding with the truck during lane changes.
The user manual has been added to the homepage of the wiki, providing all necessary instructions for using the simulation.
Due to time constraints, we were unable to implement a turning signal for the AV/Tesla.