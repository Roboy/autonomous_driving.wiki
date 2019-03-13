# III. Creating a map

## III.1. Configuration
define relations in your robot frame in urdf file
base_link is origin of your robot. 
IMU needs to sit in base_link.


## III.1. Tuning Pure Scan Matching
If using IMU, set tracking frame IMU

estimate your robots dynamics. how much will it have rotated and moved between scans? 
how easy do you want the scan matcher to shift scans around? remember: if you set a very high weight, your robot will be stuck in one place with the environment passing by. But setting it too low the scan matcher will places scans just somewhere.

accumulated in submaps. You don't want any broken ones. so a submap has to have clear borders and a meaningful obstacle places. 

## III.2. Tuning Scan Matching with IMU
after you get decent submaps out of 

## III.3. Tuning global optimization

## III.4. Save a map

When being run with the `offline`-node set, Cartographer will save a `.pbstream`-file next to the loaded `.bag`-file upon finishing the optimization. 
If cartographer is run in online mode, follow the instructions [here](https://github.com/Roboy/cartographer_ros/tree/roboy#saving) to save a `.pbstream`-file.

When running pure localization as described in the next chapter, Cartographer will load a specified `.pbstream`-file as its map localization is being performed on. It will also publish that map on the `/map` topic. 

If you prefere or need to convert a `.pbstream`-file into a `.yaml` and `.pgm` pair, i.e. for manually publishing through `map-server`, see [here](https://github.com/Roboy/cartographer_ros/tree/roboy#publishing). This comes in very handy when you need to [make certain adaptions to the map](https://github.com/Roboy/cartographer_ros/blob/roboy/README.rst#editing) such as additional obstacles which might be required i.e. by the global planner. 
