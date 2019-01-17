# Overview

The extrinsic calibration is needed to get the relative translation and rotation between camera and lidar. This enables us to overlay information gathered by the camera (curbs etc.) on the map that is provided by lidar slam. The calibration is done with the implemention of this paper. It is a 4-step process.

1. radlocc_collect (ROS): This is a rosnode of a package that allows to record sample shots (camera + lidar data) that are used for calibration.
2. RADOCC (MATLAB, [official documentation](http://www-personal.acfr.usyd.edu.au/akas9185/AutoCalib/AutoCamDoc/index.html)): Gives us the camera intrinsic parameters out of the recorded samples. The camera intrinsics are needed for getting the extrinsics in step 3
3. RADLOCC (MATLAB, [official documentation](http://www-personal.acfr.usyd.edu.au/akas9185/AutoCalib/AutoLaserCamDoc/index.html)): Calculates extrinsics. It's a little difficult to use that tool. More in detail below.
4. radlocc_convert (ROS): This converts the MATLAB results to a format usable in ROS
5. static_transform_publisher (ROS): Output the results of the calibration as tf messages.


# Tutorial
## Example dataset

The following zip file contains a dataset of pictures that were recorded at Roboy and that were used in the creation of this tutorial.

**roboy_calibration_example_dataset.zip**
(TODO: upload and link example dataset as soon as we know which fileserver to use)

## Comment for recording datasets for calibration
Some notes about environment if sample recording
The recording of the samples should be done in an open space that allows to move around a lot with the board (to the sides and different distances to camera). Ground floor at Roboy is a good idea.

To create a variety of board positions do a combination things:

1. Move left and right
2. Move forward and backwards
3. Rotate board left and right
4. Rotate board up and down
5. Always make sure that all squares are visible (also don't occlude squares with your fingers)

As written in the paper the calibration error converges after 20 samples. I would recommend to take around 25-30 sample shots in step 1 because some of the samples might not be detected by RADLOCC.

IMPORTANT: record in the same camera resolution that you will use later


## Calibration process
### 1. Sample collection (radlocc_collect)
#### What you need
* 1 or 2 people
* a checker-board
* a ruler to measure the size of the squares on board (The one I used has squares 108x108 mm)
* an open space
* SICK lidar
* camera
* switch
* power-supply for lidar (should be around 16V)
* a setup where lidar and camera don't change their relative position and rotation
* ROS

#### Process description
If you have 2 people:
1. Read "Some notes about environment if sample recording" first
2. Setup lidar and camera
3. Run camera nodes: "roslaunch realsense2_camera rs_camera.launch" (change .launch file if you want to change resolution or FPS, always choose same resolution as you will use later)
4. Run lidar nodes: "roslaunch sick_scan sick_lms_1xx.launch -use-binary-protocol"
5. Verify that both data streams are correct: "rostopic echo /scan" and "rostopic echo /camera/color/image_raw" → if your terminal is full of numbers you are correct
6. Create directory for your samples: "mkdir sample_dir"
7. Start radlocc_collect: "rosrun radlocc_calibration radlocc_collect laserscan:=/scan image:=/camera/color/image_raw _output_dir:=sample_dir" 
8. Follow the information in terminal. Press enter for every sample. If you have enough samples type "q" and enter.
Person A moves to different positions with board in hand 
Person B presses enter for every shot (25-30 shots recommended)
9. Everything you need for RADOCC and RADLOCC is stored in sample_dir

If you are alone:
1. Read "Some notes about environment if sample recording" first
2. Setup lidar and camera
3. Run camera nodes: "roslaunch realsense2_camera rs_camera.launch" (change .launch file if you want to change resolution or FPS, always choose same resolution as you will use later)
4. Run lidar nodes: "roslaunch sick_scan sick_lms_1xx.launch -use-binary-protocol"
5. Verify that both data streams are correct: "rostopic echo /scan" and "rostopic echo /camera/color/image_raw" → if your terminal is full of numbers you are correct
6. Open rviz: Panels > Displays, Add > By topic: /camera/color/image_raw → This shows you the camera stream
7. Start recording a rosbag: "rosbag record /scan /camera/color/image_raw -O samples.bag" (make sure to have enough space on your system (2-3 GB))
8. Move around with the board in hand. Record different positions and rotations while constantly checking in rviz if the board is fully in the picture. Stand still for a second whenever you would like to take a shot (25-30 shots recommended).
9. Stop recording rosbag: Ctrl+C in terminal window
10. Start radlocc_collect: "rosrun radlocc_calibration radlocc_collect laserscan:=/scan image:=/camera/color/image_raw _output_dir:=sample_dir"
11. Replay rosbag: "rosbag play samples.bag"
12. In radlocc_collect: press enter whenever you are standing still. Type "q" and enter once you're done
13. Everything you need for RADOCC and RADLOCC is stored in sample_dir
14. remove Rosbag: "rm samples.bag" (you don't want it to take up so much space on your system)

After you are finished transfer "sample_dir" to whatever system your MATLAB is on.


###  2. Camera intrinsics (RADOCC)
#### What you need
* sample folder created in 1
* MATLAB (system does not need to be Linux and you don't need ROS (I did step 1 on Linux VM and steps 2&3 on MacOS host))

#### Process description
Official documentation here, but since I am a MATLAB noob myself, I decided to make a step-by-step tutorial for dummies to save other people some time:

1. Make sure you know a little bit about MATLAB or have somebody helping you that does. Trust me: otherwise it can be frustrating;)
2. Copy the "sample_dir" into the RADOCC directory  (here called "RADOCC_dir")
3. On matlab terminal, navigate to "sample_dir": "cd RADOCC_dir/sample_dir"
4. Type "calib" and enter. A GUI opens.
5. On GUI, press "Read images" and follow instructions in terminal. If no images were found check if you're in "sample_dir" (Can use "pwd" to check)
6. On GUI, press "Extract Grid corners". It might happen that it fails to read some images. If you want to keep calibration error small, make sure that at least 20 images are detected correctly. (Remember that our calibration board has 108x108mm)
7. (Optional) Press "Show Extrinsics" or "Reproject on Image" to check the plausibility of results
8. On Gui, press "Calibration". This saves calibration results in workspace
9. Type save("Calib_Results.mat"). This saves all variables of the work space in one file. Make sure to spell it out correctly because the string is hard-coded in RADLOCC (step 3).
10. Move file "Calib_Results.mat" to the RADLOCC directory (watchout: that's the other directory) (here called RADLOCC_dir)
If something goes wrong in MATLAB and you need to redo it, always type "clear" first. This clears the MATLAB Workspace and can be helpful.

### 3. Camera-Lidar Extrinsics (RADLOCC)
#### What you need
sample folder created in 1
MATLAB (system does not need to be Linux and you don't need ROS (I did steps 1&4 on Linux VM and steps 2&3 on MacOS host))
 "Calib_Results.mat" from 2
patience;)
#### Process description
Official documentation here, but since I am a MATLAB noob myself, I decided to make a step-by-step tutorial for dummies to save other people some time:

1. Make sure you know a little bit about MATLAB or have somebody helping you that does. Trust me: otherwise it can be frustrating;)
2. Copy the "sample_dir" into the RADLOCC directory  (here called "RADLOCC_dir")
3. Make sure you copied "Calib_Results.mat" into  "RADLOCC_dir" (see RADOCC tutorial)
3. On Matlab folder browser, right-click "RADLOCC_dir" and "Add to Path: Selected folders and subfolders"
4. On matlab terminal, navigate to "RADLOCC_dir": "cd RADLOCC_dir"
Type "RADLOCC" and enter. A GUI opens.
5. On GUI, press "Read Data" and follow instructions. If it says "File does not exist", make sure that you spelled it out correctly and the files are in the MATLAB path.
6. On GUI, press "Auto select". (Now it gets a little tricky. I will now describe how I personally reached good results. Can differ according to your recorded samples)
7. Enter default values first
8. When it says "Please validate the selected board lines in the following scans" change the number of the selection if necessary.
9. Answer "y" to "Would you like to manually select the failed scans?" and choose select appropriate regions in opened window.
10. Inspect the figure of the board positions. If they don't look plausible something went wrong.
11. Number of planes selected is printed on console. For the calibration error to converge the number should be 20. If you are far of you should consider recording new samples with radlocc_collect.
12. On GUI, press "Calibrate". 
13. On GUI, press "Laser onto Image" and inspect a few image numbers if they look plausible.
14. Type save("LaserCalibResults.mat"). This saves all variables of the work space in one file.  Make sure to spell it out correctly because the string is hard-coded in radlocc_convert (step 4).
15. Move "LaserCalibResults.mat" to your ROS system.

If something goes wrong in MATLAB and you need to redo it, always type "clear" first. This clears the MATLAB Workspace and can be helpful.

Example of Laser onto image (i don't know what the big ellipses should mean, probably a bug):

**insert pictures**


### 4. Convert calibration results to ROS format (radlocc_convert)
#### What you need
* ROS system
* "LaserCalibResults.mat" from 3

#### Process description
1. "rosrun radlocc_calibration radlocc_convert --format yaml FOLDER_CONTAINING_LASER_CALIB"
2. find translation (xyz) and rotation (rpy) on terminal output (Note that if your try it with the same dataset the results might vary slightly depending on the manual selection of the failed scans)

xyz: [0.60065, 1.69362, 2.65144]

rpy: [ 2.45415, -1.23914, -0.95749]

### 5 Publish tf messages
Finally, to publish tf messages in ROS you can run the static_transform_publisher from the tf package. It has the following form:


`rosrun tf static_transform_publisher X Y Z YAW PITCH ROLL LIDAR_FRAMENAME CAMERA_FRAMENAME UPDATE_FREQUENCY`


As the transform is static, we choose a low update frequency of 1000 ms:


`rosrun tf static_transform_publisher 0.60065 1.69362 2.65144 -0.95749 -1.23914 2.45415 laser camera_color_optical_frame 1000`


You can take a look in rviz now and visualize the tf frames and check of their relative position and translation looks plausible.



Once you are sure that you did the calibration right you can add the following line to your roslaunch file:

_&lt;node pkg="tf" type="static_transform_publisher" name="calibration_broadcaster" args="X Y Z YAW PITCH ROLL LIDAR_FRAMENAME CAMERA_FRAMENAME UPDATE_FREQUENCY" /&gt;_
