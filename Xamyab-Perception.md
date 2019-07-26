# Installation
Install these packages to use the Kinect for XBox One camera.

## lifreenect2
Clone this repository (anywhere but NOT inside your `catkin_ws/src`) and follow the instructions in `README`. You can skip all the optional installations: https://github.com/OpenKinect/libfreenect2

To check your installation, go to `libfreenect2/build/` and try
```bash
./bin/Protonect
```
It should show 4 video channels (Infrared, RGB, Depth and Point Cloud). If you need `sudo` permission to run the above, make sure you set up udev rules for device access: `sudo cp ./platform/linux/udev/90-kinect2.rules /etc/udev/rules.d/`, then replug the Kinect.

## iai_kinect2
This is a collection of tools and libraries for a ROS Interface to the Kinect One (Kinect v2).
It contains:
- a calibration tool for calibrating the IR sensor of the Kinect One to the RGB sensor and the depth measurements
- a library for depth registration with OpenCL support
- the bridge between libfreenect2 and ROS
- a viewer for the images / point clouds

https://github.com/code-iai/iai_kinect2

Clone this repository into your catkin workspace, install the dependencies and build it:
```bash
cd ~/catkin_ws/src/
git clone https://github.com/code-iai/iai_kinect2.git
cd iai_kinect2
rosdep install -r --from-paths .
cd ~/catkin_ws
catkin_make -DCMAKE_BUILD_TYPE="Release"
```

## Running the program
After installing these packages, run 
```bash
roslaunch kinect2_bridge kinect2_bridge.launch
```
If the `roslaunch` throws errors, it'd probably have some issues with your graphic card driver. First, search for **Software Update** application and update your Ubuntu. Next, go to **Setting > Software Sources** and click on **Additional Drivers** tab. Wait until it loads all the drivers, and then choose the NVIDIA driver option. Click **Apply** and then restart your laptop. Finally, re-run `roslaunch kinect2_bridge kinect2_bridge.launch`.

# Kinect with ROS

## ROS Topics for the Kinect
To display ROS topics for the Kinect, run
```bash
rostopic
```

Kinect ROS topics start with `/kinect2`. Such examples include
- /kinect2/sd/image_depth_rect
- /kinect2/hd/image_color
- /kinect2/hd/points

If no Kinect ROS topics appear, check if `roslaunch` is throwing errors.

## Saving and Loading PointCloud Data
To save a bag file of the PointCloud data, run
```bash
rosbag record /kinect2/sd/points
```
To playback the data, create a launch file called `playback.launch` with the following content:
```
<launch>
  <!-- Creates a command line argument called file -->
  <arg name="file"/>

  <!-- Run the rosbag play as a node with the file argument -->
  <node name="rosbag" pkg="rosbag" type="play" args="--loop $(arg file)" output="screen"/>
</launch>
```
Run the file with the full directory name
```bash
roslaunch playback.launch file:=/ROS.bag
```
Open rviz to display the data
```bash
rosrun rviz rviz
```
Click on **add** in the Displays section, click **by topic**, and add the PointCloud2 data. Then, change the **Fixed Frame** to `kinect2_ir_optical_frame`.

# HIRO_Perception Class

The HIRO Perception Class is designed to obtain color, depth, and PointCloud data from any type of camera. 

## Implementation

From the list of rostopics for the current camera being used, pick a depth, color, and PointCloud subscriber as parameters for the Perception class. 

```python
perception = Perception(DepthSubscriber,ColorSubscriber,PointCloudSubscriber)
```

Then run the Perception class method `run()` to collect and show the color, depth, and PointCloud data.

```python
perception.run()
```