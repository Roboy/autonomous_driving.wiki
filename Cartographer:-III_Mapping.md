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

