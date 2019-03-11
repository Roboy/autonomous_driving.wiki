# I. Prerequisits & Hardware

For details on the hardware used, see [hardware (insert link)](www.google.de) section.

## I.1. Lidar
For our lidar, the sick [script](https://github.com/Roboy/autonomous_driving_src/blob/master/roboy_ad/launch/sick_lms_155.launch) provides the launch files for getting data under factory settings. Note that you will need to set the correct IP in the script. 

The Sick ROS package is kind of unstable. Sometimes, it requires you to stop the node and retry booting it even though all parameters are correct.

Test your setup through visualization in RVIZ and see if it matches your environment.

## I.2. IMU
Our [IMU (insert link](www.google.de) can be set up as stated [here](https://github.com/Roboy/autonomous_driving_src/tree/devel/roboy_ad#imu). It is optional for Cartographer but helps a lot. The [SBG_driver](http://wiki.ros.org/sbg_driver) has some special preconfigured settings like coming with a left-handed coordinate system, it includes french special characters in the ROS messages and the orientation of gravity is not intuitive according to the [ROS specifications for IMU](http://www.ros.org/reps/rep-0145.html#data-sources). We have a [conversion script](https://github.com/Roboy/autonomous_driving_src/blob/devel/roboy_ad/imu/imu_remapping.py) puting things in the right setting for us. 

Test your setup through `rostopic echo /imu` and rotate the IMU such that every coordinate points down once. If Direction of acceleration does not intuitively make sense to you right away but think about it another time. 

