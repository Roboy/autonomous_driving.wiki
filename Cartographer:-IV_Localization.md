# IV. Localization

![pure_localization.gif](https://github.com/Roboy/autonomous_driving/blob/wiki-material/wiki-material/cartographer/pure_localization.gif)

## IV.1 Map data
It is required that you have a clear map of your environment in the `.pbstream` file format created as stated in the [mapping section](https://github.com/Roboy/autonomous_driving/wiki/Cartographer%3A-III_Mapping).

Hint: For quick localization when demoing, begin the trajectory you use for mapping in the same place your demo trajectory will begin. This eases convergence of pure localization. 

## IV.2 Tuning
angular search window will allow rotations vs the original map, so you can keep that bit small
global constraint search will put you on a place in the map vs other constraints will be againgst submaps of the loaded map which are nearby