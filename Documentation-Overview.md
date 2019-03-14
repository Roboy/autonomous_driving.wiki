# Introduction
Teaching Roboy to autonomously drive the Roboy Bike is the next step in mobility for the cutest robot in town. The Autonomous Driving Team has equipped Roboy and his bike with the latest sensor technology ranging from Lidar to 3D cameras in order to SLAM their way around the campus of Technical University of Munich countless times allowing the finest global and local planning algorithms to guide Roboy on his smooth and well-PID-controlled path to his destination. 

If you want to be able to follow Roboy on his bike trip this article should give you an overview of the nuts and bolts. Feel free to dig deeper and gain a better understanding by following the links provided in this article. You should find everything from here. Everything related to the software can be found in the [main Github repository](https://github.com/Roboy/autonomous_driving) and a [separate Github repository](https://github.com/Roboy/autonomous_driving_src) only for the ROS nodes.The README gives you extensive instructions on how to install, run and tweak the software required for the autonomous ride.


# Who is this article for?
It is written for:

* future and present Roboyans
* anyone interested in robotics or autonomous driving
* adventurous ROS programmers
* in general tech savvy people
* you, thinking about building a humanoid soft robot that autonomously drives a rickshaw to [serve ice cream in the future](https://roboy.org/#roadmap)

to get a quick understanding about the project without the need for a deep-dive.

The goal of this article is that the reader understands within 5-10 minutes what this project is about and comprehends what the components of the system are and what they do. It does not require previous knowledge about autonomous driving technology. Since the Roboy project is based on ROS it is helpful to have some experience if you want to deep dive into the features but not required to understand this article. If you want to learn about ROS the official documentation is a great place to start.


**Quick note to all non-Roboyans:**

All of this work was done from October 2018 until March 2019 by students at Technical University of Munich as part of the [Roboy project](https://roboy.org/). Check out the "Team" paragraph at the bottom of the page and feel free to contact us. Please note that this article was also originally written for the internal documentation of Roboy in Confluence. We edited this article to put it here on the Github Wiki. While we try to make everything accessible that is required for the project you might come across a link to a very specific article that is not accessible for people outside of the Roboy Project. If you feel the need that this information is important for your understanding please contact us.

-----------------------

# WIP
the rest of this article after this line is WIP and will be updated soon


todo: continue transfer confluence article from confluence here

test gifs:

global planner:

<img src= "https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/global_planner_4_3.gif" width="300">

local planner: 

<img src= "https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/local_planner_4_3.gif" width="300">