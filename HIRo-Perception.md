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