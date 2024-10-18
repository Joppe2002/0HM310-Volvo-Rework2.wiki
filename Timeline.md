# Timeline of 0HM310 Project of Group 2 (Joppe, Mike, Zohra)

This wiki page documents the progress of the Societal Factors course project. Weekly updates highlight the advancements in applying theoretical concepts to the project and the development of its recreation in Unity.

## Week 1
In the first week the focus was on understanding the theory discussed during the lecture regarding the use-cases. Thereby downloading, installing and getting the Unity project running. 

## Week 2
Whilest figuring out how the project in Unity works, we also discussed potential and feasible use-cases amoung ourselves. The use-cases mentioned during the lectures (and covered in the textbook) are interstate driving, autonomous valet parking and full automation.
As a group we found that one suggested use-case didn't fully capture our interest. However, there were certain aspects, such as changing lanes and environmental awareness with regards of the other (vulnerable) road users that were interesting.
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
This week, we decided to fully focus on the Volvo project, as it proved to be more successful when starting from scratch compared to implementing the scenario in the pre-designed environment provided by the teacher.

One major setback we encountered was the size of the Volvo project, which made it too large to push to GitHub, preventing team members from accessing it. As a workaround, we decided to use OneDrive to store the project in the cloud. While this allows us to share the project, the drawback is that it can't be directly opened via the cloud, and we are still working on resolving that issue.

In the meantime, we continue to work on getting the autonomous vehicle to switch lanes between two sets of waypoints, both in the Volvo simulator and teacher's simulation environment.

## Week 7

## Week 8
 