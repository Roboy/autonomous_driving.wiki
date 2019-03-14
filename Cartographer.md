# Google Cartographer

[Google Cartographer](https://github.com/googlecartographer/cartographer_ros) is implementing a so-called `Simultaneous Localization and Mapping` algorithm, short [SLAM](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping)

We are using google cartographer release 1.0. If you use an other release, syntax will differ (compare [the cartographer documentation](https://google-cartographer.readthedocs.io/en/latest/configuration.html)). This is the reason why everything we did happend on the `roboy` branch of [our own fork](https://github.com/Roboy/cartographer_ros/tree/roboy).

Build the Cartographer as stated in the [README](https://github.com/Roboy/cartographer_ros/tree/roboy#building-cartographer).

The following documentation is purely supplemental to the tuning methodology suggested in [Cartographer ROS Documentation](https://google-cartographer-ros.readthedocs.io/en/latest/). However, if you have never worked with cartorapher before, this will be your most straight-forward introduction.
