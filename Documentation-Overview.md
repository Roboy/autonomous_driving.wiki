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

# Our Vision
As part of the Roboy project the team created a vision video at the beginning of the semester to outline the goal of the semester:

[![Vision Video](http://img.youtube.com/vi/N-CuiXY5ZXo/0.jpg)](http://www.youtube.com/watch?v=N-CuiXY5ZXo "Vision Video")


The vision of this project was simple: We want to enable Roboy to autonomously drive a passenger from the U-Bahn station Garching Forschungszentrum to the Roboy Lab. Teaching autonomous driving to Roboy also provides the base for next semester's goal where the Roboy Bike will be modified to an ice cream bike so Roboy can serve cold treats in summer

Therefore we partnered with the Bike to Rickshaw team that is mainly responsible for building the Roboy Bike, attaching the required sensors and electronics and supported us with all the hardware problems. They also equipped the Roboy Bike with a "ghost mode" allowing the bike to operate without Roboy by steering with the same MyoMuscle units that are also in use by Roboy and accelerating with the motor that is built into the bike

In parallel, the Driverless Driver team aims to provide Roboy with the means to pedal and steer the bike.

As an extra feature, team Tele Rickshaw wants to enable Roboy and his Roboy Bike to be remote controlled in VR.

# Semester Results
What we achieved (or currently at least planned until the end of the hackathon):
* mounted and integrated lidar
* mounted and integrated 3D camera 
* calibrated camera to lidar for extrinsic paramers
* created a map and localized on the map with SLAM (by using and tuning Google Cartographer) 
* wrote a custom global planner customized for rickshaw dynamics
* used local planner to navigate around obstacles
* tuned a PID controller to steer the bike
* dockerized parts of the packages that are hard to build
* demo in an indoor environent where the Roboy Bike autonomously moved to the navigation goal set in ROS

What could be done for Autonomous Driving 2.0 next semester:
* use 3D camera to detect road information (curbs, lines etc.), obstacles and pedestrians
* upgrade from 2D to 3D lidar
* 3D SLAM
* 3D map
* implement a multi dimensional occupancy grid map to signify preferred paths (prefer sidewalk over street) and adapt planner to this preference 

## Roboy Finals Video
At the end of the semester a final video was shot showing the features of the autonomous Roboy Bike:

[![Final Video](http://img.youtube.com/vi/KdW6pN4xFSY/0.jpg)](http://www.youtube.com/watch?v=KdW6pN4xFSY "Final Video")

## Demo Video
Quick demonstration showing the autonomous movement of the bike upon setting a navigation goal in ROS:

[![Demo Video](http://img.youtube.com/vi/NFuIMAr0DO4/0.jpg)](http://www.youtube.com/watch?v=NFuIMAr0DO4 "Demo Video")




# Hardware and Sensor Overview

In order to understand the core of our work, i.e. the software, one needs to first get an understanding of the hardware, sensors and what data they provide. This section should give all the necessary information for that.

## Lidar: Sick Scan LMS 1XX

<img align="left" src="https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/sick_lidar.png" width="250">

The most important sensor for this project is the [SICK Scan LMS](https://www.sick.com/de/en/detection-and-ranging-solutions/2d-lidar-sensors/lms1xx/lms111-10100/p/p109842) (LMS151-10100) 2-dimensional lidar. 

The sensor gives us 2D laserscan information (LaserScan or PointCloud2 ROS messages) which allows us to detect moving or non-moving objects @ 25Hz or 50 Hz in an 270° angle with a maximum range of 50m. It is currently mounted in the front of the bike slightly above ground level. 

We use it mainly for SLAM, i.e. the bike creates a 2D map of the environment where it is driving and it localises itself on that map (more info about that in section "Software"). Additionally, the ROS local planner can take the raw scanning data as an input for obstacle avoidance, i.e. deviating from the global path to navigate around an obstacle or pedestrian that is in the way. 

For more information about the Lidar itself, see  [SICK's webpage](https://www.sick.com/us/en/detection-and-ranging-solutions/2d-lidar-sensors/lms1xx/lms151-10100/p/p141840). Details about SLAM and other software applications can be found in the following section "Software".



## IMU: SBG Ellipse2-A
<img align="left" src="https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/imu.png" width="250">

To augment our Lidar recordings, we are also using a SBG Ellipse2-A Inertia Measurement Unit. 

Ellipse2-A is a cost-effective high performance Attitude and Heading Reference System (AHRS). Factory calibrated from -40 to 85°C, this robust inertial motion sensor provides Roll, Pitch, Heading, and Heave data. The accuracies are 0.1° Roll and Pitch over 360° and 1° Heading (Internal Magnetometers).

Due to the setting of our environment and robot, we encounter situations where the Lidar is oriented in a way which makes it more or less blind. This leads to the SLAM algorithm wandering off in some random direction. We use the IMU to add additional information about out robot's dynamics and improve our Mapping.

For more information about the IMU itself, see [SBG System's website](https://www.sbg-systems.com/products/ellipse-2-series/). Details about SLAM and other software applications can be found in the following section "Software".



## 3D Camera: Intel Realsense D435

<img align="left" src="https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/realsense.png" width="250">

The 3D/depth camera Intel Realsense D435 gives additional information about everything that is in front of the bike.

It provides regular 2D RGB video information as well as a depth stream (think of a picture but instead of color values behind every pixel you get the distance in cm) enabled by sending out an IR pattern and receiving the reflection up to a range of 10m. Both of these streams can be combined to form a colored point cloud (XYZRGB).

Based on this information you could detect and localise road information (curbs, lane markings, etc.) and pedestrians or cars. Because of the limited time this semester those projects could not be realised (see section "Future Development and Ideas"). However, the base was set in order to use this information and to overlay objects detected and localized by the 3D camera on top of the map created by lidar SLAM.

Information of the extrinsic lidar-to-camera calibration can be found in the section "Software". Details about the Realsense can be found in a [separate](https://github.com/Roboy/autonomous_driving/wiki/Hardware%3A-Calibration) article in this wiki.



## Steering angle sensor

<img align="left" src="https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/angle_sensor.jpg" width="250">

To measure the current steering angle a Hall-effect sensor is needed.

For this, our cooperating Team Bike To Rickshaw installed a Hall-effect sensor on the bike. By measuring the magnetic field this sensor picks up the change in angle towards the neutral position. The angle is then published to the ROS network.

In order to achieve accurate steering by implementing a steering controller (see Software Overview section) a steering angle sensor is needed to get the current angle. 


## Myo-muscles for steering

<img align="left" src="https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/myo-muscle.png" width="250">


To keep it very simple, the consist out of a winch motor that can pull a string. This mimics the way human muscles contract and by using two muscles working in opposite directions (antagonist muscles, compare biceps and triceps) back-and-forth movement is possible.

By placing one Myo-muscles on each side the Roboy Bike can steer itself without the help of Roboy. Together with the angle sensor and the PID steering controller ghost mode steering (steering without the help of Roboy) can be achieved.


-----------------------

# WIP
the rest of this article after this line is WIP and will be updated soon


todo: continue transfer confluence article from confluence here

test gifs:

global planner:

<img src= "https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/global_planner_4_3.gif" width="300">

local planner: 

<img src= "https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/local_planner_4_3.gif" width="300">