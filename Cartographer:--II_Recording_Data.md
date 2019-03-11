# II. Recording Data

Think the environment
try to understand what the lidar will see
get an estimation of the lidars capabilities
Think the IMU... does it have too much noise

## II.1. Understand your environment
Where is your lidar mounted? How is it mounted? Is it a little tilted? 
What will it see?
Take all of those into consideration and adapt lidar position if necessary. 

## II.2. Adapt to features
Do you have distinct features in the environment that can be used for lidar scan matching? 
Plenty of humans walking about? cars driving by? cartographer can deal with that, you need to adapt voxel filter size accordingly. However, humans that walk, stop to watch you and then suddenly walk again can be understood as features and mess up your recording. So in case you have a feature poor environment (like outdoors in grassland with just a few trees) make sure this doesn't happen.

