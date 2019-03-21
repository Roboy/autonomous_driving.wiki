# Google Cartographer

<img align="right" src="https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/overview/cartographer.png" width="250">

The first steps in our software is to create a map and localize the bike on that map by using the [SLAM](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping) tool [Google Cartographer](https://github.com/googlecartographer/cartographer).

To enable autonomous driving Roboy needs to get an understanding of his environment, i.e. the static and dynamic objects around him. This starts with building a map that describes your static environment. Roboy then uses it to localize himself and other moving objects (pedestrians, cars) on the map and plan the path to his desired destination accordingly. We use the laserscan data from the lidar sensor to record data while we are driving around to build a map. Once the whole map of an area is built Roboy can then at a later stage compare the current laserscan to the previously built map to figure out at which position he currently is. The combination of building a map and localizing yourself on the map is called SLAM (Simultaneous Localization And Mapping).

We use the [ROS implementation](https://github.com/googlecartographer/cartographer_ros) of Google Cartographer for that. For general information about the tool check out the [Cartographer ROS Read the Docs site](https://google-cartographer-ros.readthedocs.io/en/latest/).

We are using google cartographer release 1.0. If you use an other release, syntax will differ (compare [the cartographer documentation](https://google-cartographer.readthedocs.io/en/latest/configuration.html)). This is the reason why everything we did happend on the `roboy` branch of [our own fork](https://github.com/Roboy/cartographer_ros/tree/roboy).

Build the Cartographer as stated in the [README](https://github.com/Roboy/cartographer_ros/tree/roboy#building-cartographer).

The following documentation is purely supplemental to the tuning methodology suggested in [Cartographer ROS Documentation](https://google-cartographer-ros.readthedocs.io/en/latest/). However, if you have never worked with cartorapher before, this will be your most straight-forward introduction.
