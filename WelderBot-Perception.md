# WelderBot Perception

## Installation
Install these packages to use the Kinect for XBox One camera.

### lifreenect2

https://github.com/OpenKinect/libfreenect2

### iai_kinect2
This is a collection of tools and libraries for a ROS Interface to the Kinect One (Kinect v2).
It contains:
- a calibration tool for calibrating the IR sensor of the Kinect One to the RGB sensor and the depth measurements
- a library for depth registration with OpenCL support
- the bridge between libfreenect2 and ROS
- a viewer for the images / point clouds

https://github.com/code-iai/iai_kinect2

### OpenNI 
https://github.com/OpenNI/OpenNI

### Running the program
After installing these packages, run 
```
roslaunch kinect2_bridge kinect2_bridge.launch
```
