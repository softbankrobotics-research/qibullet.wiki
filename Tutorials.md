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
```

***
## Interacting with the robot

***
## ROS Interface

__Under Construction...__
