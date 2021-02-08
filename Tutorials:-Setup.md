## Launching and stopping a simulation
The simulation can be launched using two different modes, as pictured below.
<p align="middle">
    <img src="https://raw.githubusercontent.com/softbankrobotics-research/qibullet/master/resources/images/simulation_modes.png" align="middle" width="60%"/>
</p>

The simulation can be launched using a __SimulationManager object__:
```python
from qibullet import SimulationManager

if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client_id = simulation_manager.launchSimulation(gui=True)

    # Your code here...
```

This code snippet will launch a simulated instance, and will spawn an OpenGL rendering window. The ___gui___ parameter allows the user to choose whether to display a graphical interface or not (__GUI__ or __DIRECT__ mode). You can theoretically launch an unlimited amount of simulated instance in headless - without a GUI - mode (the limit is set by the computing power available), but only one at a time with a GUI.

<p align="middle">
    <img src="https://raw.githubusercontent.com/softbankrobotics-research/qibullet/master/resources/images/simulation_instances.png" align="middle" width="60%"/>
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

In this snippet, we launch a simulation instance in __GUI__ mode, and _n_ instances in __DIRECT__ mode: the `launchSimulation` method will return the id of the created instance. Please note that the _n_ created instances will run in the same process and won't be parallelized.

Since [qibullet 1.4.0](https://github.com/softbankrobotics-research/qibullet/releases/tag/1.4.0) the __shared_memory_server__ (experimental) feature allows you to parallelize the motion servers of your headless simulation instances, using the __SHARED_MEMORY_SERVER__ pybullet mode (see the [pybullet documentation](https://docs.google.com/document/d/10sXEhzFRSnvFcl3XxNGhnD4N2SedqwdAvK3dsihxVUA/edit#) for more details). This feature allows you to handle multiple instances much more efficiently. 

<p align="middle">
    <img src="https://user-images.githubusercontent.com/11226450/74962993-3fd01480-5411-11ea-94cb-5a12025c6c83.png" align="middle" width="75%"/>
</p>

The above graph describes a simple comparison between the headless modes when handling multiple instances. __Be aware that this feature is computationally expensive, always create strictly less instances than you number of CPU cores__. The following snippet describes how to create two instances in that mode:
```python
simulation_manager = SimulationManager()
client_a = simulation_manager.launchSimulation(gui=False, use_shared_memory=True)
client_b = simulation_manager.launchSimulation(gui=False, use_shared_memory=True)

# Your code here...

simulation_manager.stopSimulation(client_a)
simulation_manager.stopSimulation(client_b)
```

The __SimulationManager__ object can also be used to reset or stop a simulated instance:
```python
simulation_manager = SimulationManager()
client_id = simulation_manager.launchSimulation(gui=True)
simulation_manager.resetSimulation(client_id)
simulation_manager.stopSimulation(client_id)

# Your code here...
```

The methods can be called independently, `resetSimulation` will remove all of the simulated objects in an instance but leave the instance running, while `stopSimulation` will stop the instance.

By default, a simulated instance will have a gravity of -9.81m/s^2 on the world's Z axis. Calling the `getGravity` method of __SimulationManager__ (getting the gravity of a simulated instance) on a default simulated instance will henceforth return [0.0, 0.0, -9.81]. The gravity of said simulated instance can be updated with the `setGravity` method of __SimulationManager__:
```python
client_id = simulation_manager.launchSimulation(gui=True)

# Simulating things on the moon in the client_id instance
simulation_manager.setGravity(client_id, [0.0, 0.0, -1.62])

# Get the gravity of the client_id instance
gravity = simulation_manager.getGravity(client_id)
```

## Spawning a virtual robot in the simulation

A virtual robot can be spawned using the simulation manager:
```python
from qibullet import SimulationManager
from qibullet import RomeoVirtual
from qibullet import PepperVirtual
from qibullet import NaoVirtual

if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client_id = simulation_manager.launchSimulation(gui=True)
    pepper = simulation_manager.spawnPepper(
        client_id,
        spawn_ground_plane=True)

    nao = simulation_manager.spawnNao(
        client_id,
        translation=[0, 2, 0],
        quaternion=[0, 0, 0, 1])

    romeo = simulation_manager.spawnRomeo(
        client_id,
        spawn_ground_plane=False)

    # Your code here...
```
In this snippet:
* A virtual Pepper will be spawned in the `client_id` instance, at the origin of the simulation world frame with no rotation on its base. A ground will also be spawned at the same time. 
* A virtual NAO will be spawned in the `client_id` instance, at the position [0, 2, 0] in the simulation world frame with no rotation.
* A virtual Romeo will be spawned in the `client_id` instance, at the origin of the simulation world frame with no rotation.

By default, the `translation` and `quaternion` parameters are respectively set to [0, 0, 0] and [0, 0, 0, 1]. The `spawn_ground_plane` parameter is set to False by default.

A virtual robot can also be spawned using the __PepperVirtual__, __NaoVirtual__ or __RomeoVirtual__ class directly, but the virtual environment needs to be launched first:
```python
pepper = PepperVirtual()
nao = NaoVirtual()

pepper.loadRobot(
    translation=[0, 0, 0],
    quaternion=[0, 0, 0, 1],
    physicsClientId=client_id)

nao.loadRobot(
    translation=[0, 2, 0],
    physicsClientId=client_id)

# Your code here...
```


## Removing a virtual robot from the simulation

A spawned virtual robot can be removed from a simulated instance using the simulation manager:
```python
from qibullet import SimulationManager
from qibullet import NaoVirtual

if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client_id = simulation_manager.launchSimulation(gui=True)
    nao = simulation_manager.spawnNao(
        client_id,
        spawn_ground_plane=True)

    # Your code here...

    simulation_manager.removeNao(nao)
```
In this snippet: 
* A virtual NAO will be spawned in the `client_id` instance along with a ground plane.
* The spawned NAO will be removed from the instance.

The __NAO__, __Pepper__ and __Romeo__ robots can be removed from a simulated instance by respectively using the methods `removeNao`, `removePepper` and `removeRomeo`



## Manual vs Auto stepping

By default, when a simulation is launched with the simulation manager, simulation stepping is done automatically (in GUI or DIRECT mode). If one wants to manually step the simulation, the `auto_step` parameter should be set to False when launching the simulation. The simulation then needs to be stepped manually, using the `stepSimulation` method of the simulation manager.
```python
from qibullet import SimulationManager


if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client_id = simulation_manager.launchSimulation(gui=True, auto_step=False)

    try:
        while True:
            # Your code here...
            simulation_manager.stepSimulation(client)

    except KeyboardInterrupt:
        pass

    simulation_manager.stopSimulation(client)
```
In this snippet: 
* A simulation (with a GUI and manual stepping) is spawned.
* A loop contains some user code, and the `stepSimulation` method, stepping the simulation.
* The simulation is stopped.

## Documentation
For a more complete overview of the __qiBullet__ API, please see the [API documentation](https://softbankrobotics-research.github.io/qibullet/api/).