# Basic Pawn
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
floats_in[:2] --> location (x, y, z)
floats_in[:5] --> rotation (roll, pitch, yaw)

Sends floats_out to tcpRelay:
floats_out = Three random floats between 0. and 1.
```
