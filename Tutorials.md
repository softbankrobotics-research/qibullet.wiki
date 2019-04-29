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
The simulation can be launched using a __SimulationManager object__:
```python
from qibullet import SimulationManager

if __name__ == "__main__":
    client_id = simulation_manager = SimulationManager(gui=True)
```

This code snippet will launch a simulated instance, and will spawn an OpenGL rendering window.
***
## Interacting with the robot

***
## ROS Interface

__Under Construction...__
