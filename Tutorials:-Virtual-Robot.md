The Python API allowing to interact with a virtual robot is voluntarily close to the one provided by the [NAOqi framework](http://doc.aldebaran.com/2-5/naoqi/index.html) in order to minimize the amount of work required to interface an existing code with our simulation.

## Controlling a virtual robot

### Joint control
The joints of a virtual robot can be controlled using the _setAngles_ method:
```python
pepper.setAngles(["HeadYaw", "HeadPitch"], [0.5, 0.3], [0.1, 0.1])
time.sleep(2.0)
pepper.setAngles("HeadYaw", 0.6, 0.6)
```

The joints can be controlled independently or simultaneously. The desired angular position has to be specified in radians, along with the percentage of the max speed to be applied on the movement.

### Postures
Typical [NAOqi postures](http://doc.aldebaran.com/2-5/family/pepper_technical/postures_pep.html#pepper-postures) can be applied onto the robot with the _goToPosture_ method:
```python
pepper.goToPosture("Stand", 0.6)
```
The name of the posture has to be specified, along with the percentage of the max speed to be applied onto the movement. The following postures are currently available for the virtual Pepper robot:
* "Crouch"
* "Stand"
* "StandZero" (or "StandInit")

### Base control
The base of the robot can be controlled via the _moveTo_ method, using positions:
```python
# Move to the specified [x, y, theta] coordinates in the robot frame, 
# synchronous call
pepper.moveTo(1.0, 1.0, 0.0, frame=PepperVirtual.FRAME_ROBOT)

# Move to the specified [x, y, theta] coordinates in the robot frame, 
# asynchronous call
pepper.moveTo(0.0, -1.0, 1.39, frame=PepperVirtual.FRAME_WORLD, _async=True)
```

<p align="middle">
    <img src="https://raw.githubusercontent.com/ProtolabSBRE/qibullet/master/ressources/pepper_moveTo.gif" align="middle" width="60%"/>
</p>

The base can be controlled in the __WORLD__ frame or in the __ROBOT__ frame, __synchronously__ or __asynchronously__. The user can also specify a speed in m/s, using the ___speed___ parameter.

The base of the robot can also be controlled using speeds, through the _move_ method:
```python
# Apply a speed [x_vel, y_vel, theta_val] on the robot's base, in the 
# robot frame. It is an asynchronous call
pepper.move(1.0, 0.5, 0.1)
```

The parameters are expressed in m/s for the translational speeds, and in rad/s for the rotational speed.

## Sensing with a virtual robot

### Cameras
To retrieve information from a robot's cameras, you have to subscribe to that specific camera:
```python
import cv2
from qibullet import SimulationManager
from qibullet import PepperVirtual


if __name__ == "__main__":
    simulation_manager = SimulationManager()
    client = simulation_manager.launchSimulation(gui=True)
    pepper = simulation_manager.spawnPepper(client, spawn_ground_plane=True)
    
    # Subscribing to the bottom RGB camera
    pepper.subscribeCamera(PepperVirtual.ID_CAMERA_BOTTOM)

    while True:
        # Retrieving and displaying the synthetic image using OpenCV
        img = pepper.getCameraFrame()
        cv2.imshow("bottom camera", img)
        cv2.waitKey(1)
```

The following cameras are available, and can be subscribed to using the _subscribeCamera_ method:
* RGB top camera (ID_CAMERA_TOP)
* RGB bottom camera (ID_CAMERA_BOTTOM)
* Depth camera (ID_CAMERA_DEPTH)

The _getCameraFrame_ method can then be used to retrieve a synthetic camera frame. The obtained RGB images have a ___np.uint8___ type, and the obtained depth images a ___np.uint16___ type. 

### Lasers
TODO

### Joint positions
TODO

### Base position
TODO

### Self collisions
TODO
