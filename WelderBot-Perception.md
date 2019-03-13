# WelderBot Perception

## Installation
Install these packages to use the Kinect for XBox One camera.

### lifreenect2

https://github.com/OpenKinect/libfreenect2

To check your installation, go to `libfreenect2/build/` and try
```
./bin/Protonect
```
It should show 4 video channels. If you need `sudo` permission to run the above, make sure you set up udev rules for device access: `sudo cp ./platform/linux/udev/90-kinect2.rules /etc/udev/rules.d/`, then replug the Kinect.

### iai_kinect2
This is a collection of tools and libraries for a ROS Interface to the Kinect One (Kinect v2).
It contains:
- a calibration tool for calibrating the IR sensor of the Kinect One to the RGB sensor and the depth measurements
- a library for depth registration with OpenCL support
- the bridge between libfreenect2 and ROS
- a viewer for the images / point clouds

https://github.com/code-iai/iai_kinect2

Clone this repository into your catkin workspace, install the dependencies and build it:
```
cd ~/catkin_ws/src/
git clone https://github.com/code-iai/iai_kinect2.git
cd iai_kinect2
rosdep install -r --from-paths .
cd ~/catkin_ws
catkin_make -DCMAKE_BUILD_TYPE="Release"
```
 
### OpenNI 
Please STOP. Go to **Running the program** section and try it before installing this.
https://github.com/OpenNI/OpenNI

### Running the program
After installing these packages, run 
```
roslaunch kinect2_bridge kinect2_bridge.launch
```

https://medium.com/@zhanwenchen/install-cuda-9-2-and-cudnn-7-1-for-tensorflow-pytorch-gpu-on-ubuntu-16-04-1822ab4b2421

## Next steps
* [ ] Visualize the data through rviz to check the ROS nodes (without writing code) 
* [ ] Try to connect the camera with ROS to show RGB, Depth channels
* [ ] Try to get the point cloud data
