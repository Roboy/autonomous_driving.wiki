# II. Recording Data

The easy answer:
```
roslaunch roboy_ad sensors.launch
rosbag record /scan /imu
```
However, what could possibly go wrong?

## II.1. Understand your hardware
The [Lidar we used](https://github.com/Roboy/autonomous_driving/wiki/Hardware%3A-Lidar) had a nominal range of 50m. However, we experienced that it was not able to see a matt black door 5m away from it.

An IMU measures accelerations. If you give the bike a quick ride over very bumpy ground your recordings will have so much noise that it renders all IMU data unusable. 

## II.2. Understand your setup
Having a Lidar range of several, the smallest tilting of the lidar would lead to massive changes in the environment at far distances. In example

In our case, the Lidar had to be mounted in a way such that its 2D plane of sight was approximately 15cm above ground. Like this, the tiniest tilts in the pavement would lead to 


## II.1. Understand your environment
Where is your lidar mounted? How is it mounted? Is it a little tilted? 
What will it see?
Take all of those into consideration and adapt lidar position if necessary. 
Think the environment
try to understand what the lidar will see
get an estimation of the lidars capabilities
Think the IMU... does it have too much noise

## II.2. Adapt to features
Do you have distinct features in the environment that can be used for lidar scan matching? 
Plenty of humans walking about? cars driving by? cartographer can deal with that, you need to adapt voxel filter size accordingly. However, humans that walk, stop to watch you and then suddenly walk again can be understood as features and mess up your recording. So in case you have a feature poor environment (like outdoors in grassland with just a few trees) make sure this doesn't happen.
