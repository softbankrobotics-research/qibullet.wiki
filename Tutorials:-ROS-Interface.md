In this tutorial we will detail how to setup the __qiBullet ROS wrapper__, allowing to connect __qiBullet__ to the __ROS framework__ via a simple Python script. If you are not familiar with the __ROS__ framework, you might want to take a look at some [ROS tutorials](http://wiki.ros.org/ROS/Tutorials) before reading this one. The __ROS wrapper__ for __qiBullet__ has been tested on [__ROS Kinetic__](http://wiki.ros.org/kinetic), [__ROS Indigo__](http://wiki.ros.org/indigo), and more recently [__ROS Melodic__](http://wiki.ros.org/melodic).

__WARNING:__ The ROS wrappers are not covered by the unittests

<p align="middle">
    <img src="http://wiki.ros.org/melodic?action=AttachFile&do=get&target=melodic.jpg" width="28.6%" />
    <img src="http://wiki.ros.org/kinetic?action=AttachFile&do=get&target=kinetic.png" width="34%" />
    <img src="http://wiki.ros.org/indigo?action=AttachFile&do=get&target=indigoigloo_600.png" width="34%" />
</p> 

## Installations
Assuming that you installed __qiBullet__ and __ROS__, first download the meshes for your robot (the meshes will for instance be used by RViz to display your robot):
```bash
# Replace distribution by melodic, kinetic or indigo, and robot by pepper or nao
sudo apt-get install ros-distribution-robot-meshes

# For Pepper with ROS kinetic:
sudo apt-get install ros-kinetic-pepper-meshes
```

Then install naoqi_libqi and naoqi_libqicore:
```bash
# Replace distribution by melodic, kinetic or indigo
sudo apt-get install ros-distribution-naoqi-libqi
sudo apt-get install ros-distribution-naoqi-libqicore
```

You can then install naoqi_driver (bridge between ROS and naoqi) and naoqi_bridge_msgs. To do so, you can either: 
* Use the official packages provided by [ros-naoqi](https://github.com/ros-naoqi) using apt-get (you can also build them from source):
```bash
# Replace distribution by melodic, kinetic or indigo
sudo apt-get install ros-distribution-naoqi-driver
sudo apt-get install ros-distribution-naoqi-bridge-msgs
```

* Or use the [softbankrobotics-research](https://github.com/softbankrobotics-research) fork (build from source):
  * Create a __catkin workspace__
  * Clone [__naoqi_driver__](https://github.com/softbankrobotics-research/naoqi_driver), the fork of the __naoqi_driver__ repository in the workspace
  * Clone [__naoqi_bridge_msgs__](https://github.com/softbankrobotics-research/naoqi_bridge_msgs), the fork of the __naoqi_bridge_msgs__ repository in the workspace
  * Once the repositories are cloned, compile and source your workspace.

## Launching the wrapper
Create a Python script, and launch a __qiBullet__ simulation.
```python
import rospy
from qibullet import PepperVirtual
from qibullet import PepperRosWrapper
from qibullet import SimulationManager

if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client = simulation_manager.launchSimulation(gui=True)
    pepper = simulation_manager.spawnPepper(client, spawn_ground_plane=True)
```

You can then instantiate a __PepperRosWrapper__ object (respectively __NaoRosWrapper__ and __RomeoRosWrapper__ for Pepper and Nao), and use it to launch the ROS wrapper:
```python
wrap = PepperRosWrapper()
wrap.launchWrapper(pepper, "/naoqi_driver")
```

Notice the `"/naoqi_driver"` passed as a second argument to the _launchWrapper_ method: this string will be used as a namespace for some of the published and subscribed __ROS topics__. The topic names should be transparent whether you use __qiBullet__ or __naoqi_driver__.

For the sake of the tutorial, let's assume that you want to access to the top camera data within the __ROS framework__:
```python
pepper.subscribeCamera(PepperVirtual.ID_CAMERA_TOP)
rospy.spin()
```

(As specified in the [Virtual Robot section](https://github.com/softbankrobotics-research/qibullet/wiki/Tutorials:-Virtual-Robot), only one camera can be subscribed at a time, meaning that you cannot retrieve images from 2 different cameras simultaneously)

The data is published on a __ROS topic__, and the _spin_ method can be called. Remember to stop the ROS wrapper before ending the program, to correctly stop the background processes:
```python
# Your code
wrap.stopWrapper()
simulation_manager.stopSimulation(client)
```

You can now launch that script __from a terminal where you sourced the aforementioned catkin workspace__, to launch a simulation interfaced with __ROS__.

__Precision:__ A roscore needs to exist before launching this script