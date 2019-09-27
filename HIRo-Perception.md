# HIRO_Perception Class

The HIRO Perception Class ([hiro_core/Perception/HIRO_Perception.py](https://github.com/olinrobotics/hiro/blob/master/hiro_core/Perception/HIRO_Perception.py)) is designed to obtain color, depth, and PointCloud data from any type of camera. 

## Implementation

From the list of rostopics for the current camera being used, pick a depth, color, and PointCloud subscriber as parameters for the Perception class. 

```python
DepthSubscriber = '/kinect2/sd/image_depth_rect'
ColorSubscriber = '/kinect2/sd/image_color'
PointCloudSubscriber = '/kinect2/sd/points'
perception = Perception(DepthSubscriber, ColorSubscriber, PointCloudSubscriber)
```

Then run the Perception class method `run()` to collect and show the color, depth, and PointCloud data.

```python
perception.run()
```