## Installation
__qibullet__ is compatible with Python (2.7, 3.4, 3.5, 3.6). The following modules are required (please note that they will be automatically installed if you use pip):
> * numpy
> * pybullet

### Using pip
The __qibullet__ module can be installed via pip, for python 2.7 and python 3:
```bash
pip install --user qibullet
```
### From source
Clone the __qibullet__ repository, and install it on your computer:
```bash
python setup.py install --user
```

***
## Setting up the simulation environment
### Simulation Manager
The simulation can be launched using two different modes, as pictured below.
<p align="middle">
    <img src="https://raw.githubusercontent.com/ProtolabSBRE/qibullet/master/ressources/images/simulation_modes.png" align="middle" width="60%"/>
</p>

The simulation can be launched using a __SimulationManager object__:
```python
from qibullet import SimulationManager

if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client_id = simulation_manager.launchSimulation(gui=True)

    # Your code here...
```

This code snippet will launch a simulated instance, and will spawn an OpenGL rendering window. The ___gui___ parameter allows the user to choose between the __GUI__ or __DIRECT__ mode. You can theoretically launch an unlimited amount of simulated instance in __DIRECT__ mode (the limit is set by the computing power available), but only one at a time in __GUI__ mode.

<p align="middle">
    <img src="https://raw.githubusercontent.com/ProtolabSBRE/qibullet/master/ressources/images/simulation_instances.png" align="middle" width="60%"/>
</p>

```python
from qibullet import SimulationManager

if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client_gui = simulation_manager.launchSimulation(gui=True)
    client_direct_0 = simulation_manager.launchSimulation(gui=False)
    client_direct_1 = simulation_manager.launchSimulation(gui=False)
    ###
    client_direct_n = simulation_manager.launchSimulation(gui=False)

    # Your code here...
```

In this snippet, we launch a simulation instance in __GUI__ mode, and _n_ instances in __DIRECT__ mode. Note that the _launchSimulation_ method will return the id of the created instance. The __SimulationManager__ object can also be used to reset or stop a simulated instance:
```python
simulation_manager = SimulationManager()
client_id = simulation_manager.launchSimulation(gui=True)
simulation_manager.resetSimulation(client_id)
simulation_manager.stopSimulation(client_id)

# Your code here...
```

The methods can be called independently, _resetSimulation_ will remove all of the simulated objects in an instance but leave the instance running, while _stopSimulation_ will stop the instance. A Virtual Pepper can also be spawned using the simulation manager:
```python
from qibullet import SimulationManager
from qibullet import PepperVirtual

if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client_id = simulation_manager.launchSimulation(gui=True)
    pepper = simulation_manager.spawnPepper(
        client_id,
        translation=[0, 0, 0],
        quaternion=[0, 0, 0, 1],
        spawn_ground_plane=True)

    # Your code here...
```
In this snippet, a virtual Pepper will be spawned in the _client_id_ instance, at the origin of the simulation world frame with no rotation on its base. A ground will also be spawned at the same time. By default, the ___translation___ and ___quaternion___ parameters are the one specified in the snippet: We could remove them from the example, it would not alter the code's output.

***
## Interacting with the robot

***
## ROS Interface

__Under Construction...__
