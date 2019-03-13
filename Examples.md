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

2. Launch Sensor nodes
```
roslaunch roboy_ad sensors.launch
```
check if they are up and workin properly through rostopic echo

3. Launch Cartographer Pure Localization
```
docker start localization_mw
```

4. @melkonyan


99. Set Nav Goal in RVIZ