# Recipes - In work


### Vehicle with Cameras
This project shows you how to use the actor as a Player pawn (view is linked the camera's in the player pawn, not the floating spectator camera).

`bp_pythonPawn_Cameras` is equipped with three camera components, with are placed into a three-item array in its blueprint, by index:
```
0. FPV camera
1. Chase camera
2. Down camera
```
Passing a 0., 1., or 2. in the message out index 6 will active the appropriate camera and deactivate the others 

```
Components:
script: examples/cycle_cameras.py
uassets:
  - bp_tcpRelay.uasset
  - bpi_relay.uasset
  - bp_pythonPawn_Cameras.uasset

Message Out setup:
active_camera_index = 0.0, 1.0, or 2.0 
msg_out fields: '{x} {y} {z} {roll} {pitch} {yaw} {active_camera_index} {} ... '

Message In setup:
msg_in fields: '0.0 0.0 0.0' (Not used)
```

### Simulated Time-of-flight height sensor
This project simulates a time-of-flight height sensor fixed to the bottom of the vehicle.

```
Components:
script: examples/tofHeight.py
uassets: 
   - bp_tcpRelay.uasset
   - bpi_relay.uasset
   - bp_pythonPawn_tofHeight.uasset
   - bp_simpleFloor.uasset

Message Out setup:
enable_tof = disabled 0.0, enabled 1.0, default 1.0
tof_dist = max distance of the tof sensor, default is 1000.0 (10 meters)
msg_out fields: '{x} {y} {z} {roll} {pitch} {yaw} {enable_tof} {tof_dist} ... '

Message In setup:
tof_value = cm from platform to the surface of first object that returns Hit events. If no hit, returns -1.0
msg_in fields = '{tof_value} 0.0 0.0'
```

> The sensor is fixed to the bottom of the vehicle (-up vector of the pawn), but this won't be straight down while moving
You should write a python function to convert the diagonal distance of the sensor to the actual vertical distance based on its rotation. Or, if you know enough about blueprints, you can perform these operations in the unreal pawn before returning the values to python
