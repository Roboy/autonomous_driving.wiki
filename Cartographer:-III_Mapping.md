# III. Creating a map

## III.1. Basic Cartographer Configuration
First, you need to define the relations between your robot and your sensors in the according [`URDF` file](https://github.com/Roboy/cartographer_ros/blob/roboy/cartographer_ros/urdf/roboy.urdf). Note that the IMU must not have an offset towards the base_link frame, which is the origin of your robot. 

## III.2. Tune Scan Matching
This vastly depends on your robots local dynamics. Is it subject to non-holonomic constraints? Will it go very fast? Based on such considerations, you can set search windows to find scan correlations in as well as scan matching weights. Search windows are rather intuitive, considering the weights however, how easy do you want the scan matching to shift scans around? Remember: if you set a too high weight, your robot will be stuck in one place with the environment "passing by". But setting it too low the scan matcher will place scans just somewhere.

In the end, you will get the relative motion of between scans. This information is accumulated in so called `submaps` consisting of a certain number of scan messages. 

When tuning, it is vital that you avoid any broken submaps as cartographer will most likely not recover from it.  Each submap has to have clear indications on free and occupied space with shard obstacle borders. 

In our case, parameters are set in [rickshaw_local.lua](https://github.com/Roboy/cartographer_ros/blob/roboy/cartographer_ros/configuration_files/rickshaw_local.lua). In our case, the Rickshaw will not suddenly rotate or show a very dynamic acceleration behaviour. Search windows and weights have been tuned accordingly to that. 

If using an IMU, set tracking frame to `imu`, otherwise, you can use `base_link`.

## III.2. Tuning Scan Matching with IMU
after you get decent submaps out of 

## III.3. Tuning global optimization
This depends on your environment

## III.4. Save a map

When being run with the `offline`-node set, Cartographer will save a `.pbstream`-file next to the loaded `.bag`-file upon finishing the optimization. 
If cartographer is run in online mode, follow the instructions [here](https://github.com/Roboy/cartographer_ros/tree/roboy#saving) to save a `.pbstream`-file.

When running pure localization as described in the next chapter, Cartographer will load a specified `.pbstream`-file as its map localization is being performed on. It will also publish that map on the `/map` topic. 

If you prefere or need to convert a `.pbstream`-file into a `.yaml` and `.pgm` pair, i.e. for manually publishing through `map-server`, see [here](https://github.com/Roboy/cartographer_ros/tree/roboy#publishing). This comes in very handy when you need to [make certain adaptions to the map](https://github.com/Roboy/cartographer_ros/blob/roboy/README.rst#editing) such as additional obstacles which might be required i.e. by the global planner. 