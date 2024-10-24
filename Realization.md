This page will discuss the implementation of the concept in Unity.

**Volvo**

After spending some time trying to understand how the project from Basilinski works, we made the decision to divide the options, and have some research the Basilinski project, and have the rest find new options for the realization from scratch.

After trying some tutorials online about how to make the basics for a racing game, which ultimately failed, we found the template designed by Volvo, which includes a test track in Sweden, as well as a controllable Volvo XC40.

The driving characteristics of the Volvo have been altered to ease the driving on higher speeds, and the test track has been widened and excess road characteristics such as puddles and grain have been removed to simplify the project. 

We followed a tutorial on waypoint and tracking, and managed to get a cube to follow a line of waypoints, which we set to the right hand lane. We made it so that we can alter the speed of the cube, and to be able to simply replace this object with a proper truck.

This waypoint system is reused for the AV, which follows it behind the truck at the same speed. A threshold variable is used to assess whether the distance between the volvo and AV is small enough for the AV to adjust the waypoint track by a certain value in the x direction, which simulates the lane change. Until a certain distance on the second lane, the vehicle revert this x offset. During the x offset, the speed of the AV is increased as well to overtake the truck.

A log is created for the distance between both AV and volvo, and for the release of the acceleration button in 2 separate files. These can then be assessed in a Matlab script and plotted to see whether the occupant of the Volvo found the situation scary or thought it was a proper measure to release the accelerator.