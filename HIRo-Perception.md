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