# Recipes - In work

**NOTE:** All assets require the tcpRelay assets from https://github.com/igsxf22/python_unreal_relay
  - bp_tcpRelay.uasset
  - bpi_relay.uasset

### Vehicle with Cameras
This project shows you how to use the actor as a Player pawn (view is linked the camera's in the player pawn, not the floating spectator camera).
The Bravo blueprint contains three camera components in a three-item array. The Message_Out from Python contains the index of the camera to activate/keep active at index 10.

```
Vehicle: `assets/bp_pythonPawn_Bravo.uasset` 
Script: `examples/cycle_cameras.py`
Extras: None

Description: Code cycles through the three cameras attached to pawn to show how to select different cameras.

Cameras array by index:
0. FPV camera  # Fixed-forward, 130 Degrees FOV, 16:9 
1. Chase camera  # 3rd-Person camera behind the vehicle, 90 Degrees FOV, 16:9
2. Down camera  # Fixed-down camera, 60 Degrees FOV, 16:9

Message Out setup by index:
[0:5] Platform x, y, z, roll, pitch, yaw degrees (-90 pitch is nadir, 0 is level, 90 is up)
[6:9] Mount 0 roll, pitch, yaw degrees 
[9] speed: vehicle.airspeed
[10] camera_index: 0.0, 1.0, or 2.0
[11] enable_tof_sensor: 0.0
[12] tof_max_dist: 1000 (10 meters)
[12:] Not used

msg_out fields:
 '{x} {y} {z} {roll} {pitch} {yaw} {m0_roll} {m0_pitch} {m0_yaw} {speed} {camera_idx} 0.0 1000... '

Message In setup:
msg_in fields: 
 '0.0 0.0 0.0' (Not used)
```

### Vehicle with simulated Time-of-flight height sensor
This project uses the Bravo pawn to demonstrate a simulated a time-of-flight height sensor fixed to the bottom of the vehicle. The simulated time-of-flight sensor is a line-trace that returns the distance to the first collision/hit-enabled surface in centimeters, or returns -1. if the sensor is disabled or the line trace did not strike an object. The sensor is enabled if index 11 is 1.0. The line trace default max-distance is set with index 12, default 1000 cm. 
> This would make a cool reinforcement learning agent and environment

If you use the Bravo pawn as the Player pawn, it will default to using the 3rd person chase camera. You can also change the game mode to GameMode or FunctionalTestMode to use Spectator Camera as the player pawn.
```
Vehicle: `assets/bp_pythonPawn_Bravo.uasset` 
Script: examples/tofHeight.py
Extras: `assets/bp_simpleFloor.uasset`

Description: Script toggles tof_sensor on and off, and cycles through different max distance values

Message Out setup:
[0:5] Platform x, y, z, roll, pitch, yaw degrees (-90 pitch is nadir, 0 is level, 90 is up)
[6:9] Mount 0 roll, pitch, yaw degrees 
[9] speed: vehicle.airspeed
[10] camera_index: 0.0, 1.0, or 2.0
[11] enable_tof = disabled 0.0, enabled 1.0, default 1.0
[12] tof_dist = max distance of the tof sensor, default is 1000.0 (10 meters)

msg_out fields: 
 '{x} {y} {z} {roll} {pitch} {yaw} {m0_roll} {m0_pitch} {m0_yaw} {speed} 1.0 {enable_tof} {tof_dist} ... '

Message In setup:
[0] tof_value = cm from platform to the surface of first object that returns Hit events. If no hit, returns -1.0

msg_in fields: 
 '{tof_value} 0.0 0.0'
```

> The sensor is fixed to the bottom of the vehicle (-up vector of the pawn), but this won't be straight down while moving
You should write a python function to convert the diagonal distance of the sensor to the actual vertical distance based on its rotation. Or, if you know enough about blueprints, you can perform these operations in the unreal pawn before returning the values to python
