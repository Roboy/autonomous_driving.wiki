# Demo Day March 9th, 2019

## Preparation

### Leia
Build the pure localization docker as stated [here](https://github.com/Roboy/autonomous_driving/tree/devel/dockers/localization_mw).

Build the autonomous driving workspace as stated [here](https://github.com/Roboy/autonomous_driving_src/blob/master/README.md).

### Map
Have a map of your environment in the `.pbstream` file format.

### Bike
Position bike physically somewhere on the map. Pure Localization can take up to 7 seconds to converge after you start driving so make sure you have enough free space ahead. 

## Demo

1. Launch roscore
```
roscore
```
### Localization 

2. Launch Sensor nodes
```
roslaunch roboy_ad sensors.launch
```
check if they are up and working properly through `rostopic echo /scan`

3. Launch Cartographer Pure Localization
```
docker start localization_mw
```

### Hardware

4. Connect to the FPGA that controls myo-muscles for steering

5. Configure ROS to run with roscore on Leia

6. Start roboy plexus

### Navigation
7. `roslaunch roboy_navigation driving.launch` to start hardware controllers
8. `roslaunch roboy_navigation nav_lidar.launch` to start ROS navigation stack. 
9. If you're running scripts on leia, start a separate rviz window on your machine 
`rosrun rviz rviz -d path/to/catkin/workspace/src/roboy_navigation nav.rviz`


99. Set Nav Goal in RVIZ


## Troubleshooting
I ran all the scripts, but the bike is not moving. What should I do? 

* Check if the rickshaw is localized properly on the map. If not, try manualy moving the rickshaw 1-2 meters forwards and backwards
* Try setting navigation goal in RVIZ and check wheter a global plan to the goal is created (blue curve).
* Check if navigation software is working by listening to `rostopic echo /cmd_vel`. 
* Check that control commands for the hardware are being issued: `rostopic echo /roboy/control/GPIO` for rickshaw motor and `rostopic echo /roboy/middleware/MotorCommand` for the steering. 
* If control commands are being published, I have bad news for you: the problem is most probably in the hardware. 
* Check yellow LED on the motorboards is running. If not, restart the motorboards

If you've done all the steps and the bike is still not moving, grab someone from the hardware team and ask them to check the hardware. 