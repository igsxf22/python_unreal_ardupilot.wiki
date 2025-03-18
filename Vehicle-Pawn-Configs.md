# Basic Pawn - `bp_pythonPawn`
The simplest bp_pythonPawn. 

It receives a location x, y, z and rotation roll, pitch, yaw in the first six items of the message and
sets its World Location and Rotation every tick

```
Blueprint variables:
 - location (vector)
 - rotation (rotator)
 - data_live (bool)
 - floats_out (float, array, length 3)
 - floats_in (float, array, length determined when promoted to variable)
 - relay_actor (bp_tcpRelay.uasset)

Receives floats_in from tcpRelay, parses by index:
floats_in[:2] --> platform location (x, y, z)
floats_in[:5] --> platform rotation (roll, pitch, yaw)

Sends floats_out to tcpRelay:
floats_out = Three random floats between 0. and 1.
```

# Bravo Pawn - `bp_pythonPawn_Bravo`
Extension of the basic pawn with the following features:
- 3-Axis mount
- Three cameras (FPV, gimbal, chase)
- Time-of-flight height sensor

```
bp_pythonPawn_Bravo.uasset

Variables:
- Includes the main variables of the basic pawn
- mount_0_rotation (rotator)
- Cameras (three item array of Camera components)
- Speed (float - vehicle.airspeed)
- Camera_Index (int)
- Enable_TOF_Sensor (bool)
- TOF_Max_Dist (float)
- TOF_Distance (float)

Floats_in (23 items) Parsing:
[6:9]: Mount 0 Rotation (roll, pitch, yaw)
[9]: Speed
[10]: Camera_Index
[11]: Enable_TOF_Sensor
[12]: TOF_Distance
[12:]: Free

Floats_out (3 items) Parsing:
[0]: TOF_Distance
[1:]: Free
```