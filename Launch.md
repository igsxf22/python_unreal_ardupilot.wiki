Launch in this order (SITL, Python, UE5) to avoid timeouts and errors.

**1. Launch SITL**
 * From MissionPlanner, go to top left panel with icons [image here]
 * Click Simulation
 * Click Plane or MultiRotor
 * Click the Stable option
 * SITL will download and launch
 * Mission Planner will return to the main Data screen, which shows your HUD, map, and button controls
 * Vehicle params will load, go through start up actions like acquiring simulated GPS signal, and be ready for takeoff after 15 - 30 seconds

**2. Launch Python script**
 * Start the python script, ie `sitl_dronekit_to_unreal.py`

**3. Launch UE5 - Play in Editor**
 * Spectator Mode (Default) - use mouse and keyboard to navigate level and watch the vehicle with spectator camera

 * With a camera-equipped `pythonPawn` (ie bp_pythonPawn_cameras) as Player Pawn - uses camera components on the vehicle 
   * Click the blueprints dropdown button in middle-top of screen [image here]
   * Mouse through GameMode: Edit --> Create --> GameMode, save as `blankGameMode`
   * Click the blueprints dropdown again
   * Mouse through GameMode: Edit --> Pawn --> select bp_pythonPawn_Cameras, or whichever modified pawn you want to use

**4. Python and UE5 will both show "Connected" and begin exchanging data** 

**5. Vehicle will begin executing commands from dronekit in Python or commands issued in Mission Planner**