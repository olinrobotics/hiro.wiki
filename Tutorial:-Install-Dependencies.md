## Dependencies

**Warning: This page is still in construction**

In order to expedite the building process, it's often more convenient to have all the dependencies installed beforehand, even if some of them are specific to the arm.

### General Dependencies

```
cd ~/catkin_ws/src
git clone git@github.com:olinrobotics/hiro.git
```

Note that you need to have setup [Github](/olinrobotics/hiro/wiki/Tutorial:-Git) for this step to work.

### UR5 Arm Dependencies

Follow [this tutorial](https://github.com/olinrobotics/HIRo/wiki/Tutorial:-Setting-up-and-running-the-UR5-Robotic-Arm)

### STR17 Arm Dependencies

`rosdep install --ignore-src edwin_moveit_config`